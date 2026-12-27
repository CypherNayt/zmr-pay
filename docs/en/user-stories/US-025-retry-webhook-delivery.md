---
id: US-025
epic: EP-06
title: Deliver and Retry Webhook Notifications
status: proposed
priority: MVP
milestone: v0.3.0
language: en
source_version: 1
---

# US-025 — Deliver and Retry Webhook Notifications

## 1. User Story

**As an** operator,  
**I want** to deliver committed webhook events asynchronously with bounded retries and recovery,  
**So that** temporary receiver failures cannot silently lose notifications or block invoice accounting.

## 2. Context

Invoice state and event journal commit independently of third-party HTTP availability. The sender offers retryable at-least-once delivery attempts, not guaranteed success or exactly-once processing.

## 3. Scope

Operator-provisioned eligible merchant subscriptions in the alpha; no public management API. Each subscription binds a verified merchant, exact HTTPS URL and endpoint generation, enabled state, key reference and delivery policy. Require authorized configuration and documented endpoint ownership/control verification before activation; a URL change creates a new generation.

Durable delivery states: Pending, InFlight (leased), RetryScheduled, Delivered (2xx acknowledged), Failed (terminal/exhausted), Canceled. Distinguish event_id from delivery_id (stable per event and endpoint generation) and attempt number (increases with each durable claim, may represent interrupted/uncertain attempt). Outbound worker claims records with bounded leases and fencing, persists attempt outcome/next_due_at, releases or recovers after lease expiry; never holds accounting transaction across network I/O. A late worker cannot overwrite another claim’s state.

Proposed policy for review: initial attempt then up to six retries with base delays of 1m, 5m, 15m, 1h, 6h, 24h after failure; bounded jitter and Retry-After for 429/503 when valid, capped by configured maximum delay and total age (proposed 72h from first scheduled delivery). Retry transient network/timeouts, 408, 429, 5xx except documented permanent errors. Other 4xx and all 3xx terminal; no redirects; policy/security violation terminal. Any 2xx is acknowledged, not evidence that business processing happened. Response body ignored except bounded diagnostic category. Failed deliveries remain inspectable and operator can explicitly redrive under the same eligible endpoint generation with same event/delivery IDs, re-signing with current key; record a new bounded redrive cycle without resetting audit history. Disable or replace subscription cancels pending automatic sends; already in-flight requests may complete subject to lease and documented race policy. Redrive cannot bypass current security checks or re-enable a canceled generation.

SSRF boundary: production URLs HTTPS only, allowed destination port 443 by default, no userinfo, fragment or query; prefer operator allowlist. Resolve all IPv4/IPv6 candidates, reject non-global/special-use (including mapped IPv6, loopback, link-local, private, reserved, metadata services); fail closed on mixed answers. Revalidate each attempt, connect only to checked destination with original TLS SNI/hostname validation, no automatic proxy environment, redirects or unchecked resolver fallbacks. Enforce egress isolation separately. Local Regtest loopback HTTP requires explicit isolated development profile, fake credentials and no production data. No user-controlled DNS/URL tests against live external destinations.

## 4. Out of Scope

Guaranteed receiver availability, synchronous delivery during invoice commit, unrestricted callback forwarding, public subscription UI, exactly-once delivery, indefinite queues, automatic refund or fulfillment.

## 5. Business Rules

- BR-01: Delivery record is durable, merchant- and endpoint-generation-scoped with immutable event bytes and stable identity. Queue creation failure is recoverable from the committed journal.
- BR-02: Use bounded request/connect deadlines, body/header/response sizes, global and per-merchant/subscription concurrency, fair scheduling and lease fencing. Timeouts after sending are ambiguous and may cause duplicates.
- BR-03: Only a 2xx HTTP response acknowledges delivery; retry the documented transient classes within count/time budgets. Do not follow redirects or retry permanent policy failures automatically. Persist due times with jitter and cap server-supplied retry hints.
- BR-04: Crash before sending or after receiver acknowledgment but before local commit resumes with same delivery identity. Never mark Delivered without acknowledged result and committed delivery outcome.
- BR-05: Validate authorized endpoint ownership and destination on activation and each delivery. Apply SSRF protection, TLS verification, isolated egress and separate opt-in Regtest profile as specified.
- BR-06: Exhausted or terminal records remain auditable with sanitized reason and explicit operator action. Redrive preserves IDs, immutable body, attempt history and routing; canceled/disabled or replaced generations cannot be silently resumed.

## 6. Domain Model

WebhookSubscription, EndpointGeneration, WebhookDelivery (event_id, delivery_id, state, due_at, lease/fence, attempts), DeliveryAttempt, RetryPolicy and WebhookTransport. Outbox and delivery repository implement durable claim and compare-and-set. Clock and scheduler ports permit deterministic tests.

### Invariants

- INV-01: Invoice settlement remains independent of transport availability.
- INV-02: A logical delivery is never recreated on retry; state transitions are fenced and persisted.
- INV-03: No outbound request can reach an unvalidated or stale destination.

## 7. Acceptance Criteria

- [ ] AC-01: An eligible event yields one durable delivery; 2xx records Delivered, with invoice commit unaffected by a slow/unavailable receiver.
- [ ] AC-02: Timeout, 408, 429, 5xx retry according to bounded policy; 3xx/other terminal outcomes never redirect; exhaustion becomes Failed with sanitized reason.
- [ ] AC-03: Concurrent claim, crash around send/ack and lease recovery preserve identity, due times and consistent state; no guarantee of single HTTP request.
- [ ] AC-04: Unsafe endpoint, DNS rebinding/redirect, metadata/private address or invalid certificate is rejected without sending payload to an unapproved target.
- [ ] AC-05: Operator redrive of eligible failure preserves original IDs and body, logs new attempts, respects disabled/replaced generation and rechecks destination and key.

## 8. BDD Scenarios

```gherkin
Feature: Deliver and retry webhook notifications

  Scenario: Acknowledge asynchronously (AC-01)
    Given a committed event and enabled eligible subscription
    When the receiver acknowledges with HTTP 204
    Then the delivery is durably Delivered
    And the invoice commit did not wait for HTTP response

  Scenario Outline: Classify HTTP outcomes (AC-02)
    Given a pending delivery with available retry budget
    When a receiver returns <outcome>
    Then the delivery state is <state>
    Examples:
      | outcome | state |
      | timeout | RetryScheduled |
      | 408 | RetryScheduled |
      | 429 | RetryScheduled |
      | 503 | RetryScheduled |
      | 302 | Failed |
      | 400 | Failed |

  Scenario: Retry exhaustion (AC-02)
    Given a pending delivery has exhausted its retry budget
    When its last transient failure is persisted
    Then the delivery is Failed and awaits operator review

  Scenario: Acknowledgment lost locally (AC-03)
    Given a receiver returned 200 but the worker crashed before persisting it
    When its lease expires and recovery claims the delivery
    Then the same delivery ID and event body are sent again
    And an expired worker cannot overwrite the new claim

  Scenario Outline: Reject unsafe destination (AC-04)
    Given an endpoint has <problem>
    When a production attempt validates the route
    Then no payload reaches an unapproved target
    Examples:
      | problem |
      | loopback or private address |
      | link-local or metadata address |
      | public hostname resolves to mixed public and private IPs |
      | DNS changes to a prohibited address |
      | redirect to another destination |
      | invalid TLS certificate |

  Scenario: Explicit redrive (AC-05)
    Given an eligible failed delivery with retained immutable payload
    When an authorized operator redrives it
    Then the delivery keeps its IDs and endpoint generation
    And a new auditable attempt cycle uses current key and destination checks
    Given the endpoint generation was disabled or replaced
    When redrive is requested
    Then the old generation is not silently reactivated
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Retry classification, jitter bounds, age and due time calculations | AC-02 |
| Application | Fake transport, leases/fencing, acknowledgment loss, redrive | AC-01–03, AC-05 |
| Integration | Durable restart/concurrency, safe resolver and HTTP mock, TLS | AC-01–05 |
| Security | SSRF regression fixtures, egress verification, ownership/routing | AC-04–05 |

## 10. Implementation Tasks

- [ ] Review operator subscription and retry/lease policy, secure resolver/egress design.
- [ ] Write deterministic clock and transport tests including interrupted sends.
- [ ] Implement worker, durable claims, bounded delivery and redrive/audit.
- [ ] Test controlled endpoint fixtures, actual restart, queue isolation and TLS/SSRF controls.

## 11. Security & Privacy

Outbound callbacks are an SSRF risk. No arbitrary destination in event payload; reject unsafe URL and validate resolved connection on every attempt with restricted egress. Never log raw response contents or full webhook URL if sensitive; keep audit metadata scoped. Acknowledgment does not prove a downstream order was fulfilled.

## 12. Dependencies

US-023 and US-024; US-026 receiver expectations; EP-10 persistent queue, clock, protected secrets, egress and operational observability.

## 13. Open Questions

Approve alpha provisioning/ownership process, port allowlist, strict global address classifier and proxy policy; retry schedules, maximum age, concurrency, leases and redrive eligibility remain proposals. Confirm behavior for cancellation races and retained payload deletion.

## 14. Definition of Done

- [ ] All acceptance criteria and applicable failure scenarios pass.
- [ ] Relevant unit, application and HTTP integration tests pass.
- [ ] Formatting, lint and CI pass.
- [ ] Security and privacy review is complete; deferred work is tracked.
- [ ] Webhook contract, ADRs and relevant diagrams are aligned.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-06](../epics/EP-06-webhook-notifications.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)
- [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
