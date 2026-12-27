---
id: EP-06
title: Webhook Notifications
status: proposed
priority: MVP
milestone: v0.3.0
language: en
source_version: 1
---

# EP-06 — Webhook Notifications

## 1. Context

EP-03 computes committed payment state and durable domain events; EP-04 observes chain evidence; EP-05 supplies a merchant-scoped read API. Integrators need asynchronous notifications independent of invoice processing. A Paid snapshot can become obsolete or be reversed by a reorg.

## 2. Objective

Deliver authenticated, versioned invoice change events through bounded, recoverable HTTP attempts. Specify safe duplicate and out-of-order handling and corrective notifications while preserving non-custodial operation.

## 3. Business Value

Merchants can automate payment awareness and reconcile order status without continuous polling, while retaining control over fulfillment and spending keys. Integrators receive a predictable signed contract with explicit failure behavior.

## 4. Scope

- [ ] Committed invoice event mapping and durable subscription fan-out
- [ ] Signed webhook payload and timestamp verification
- [ ] Asynchronous delivery, bounded retry, failure audit and redrive
- [ ] Receiver deduplication, ordering and reconciliation guide

## 5. Out of Scope

Public subscription management UI/API, merchant checkout, SDK releases, automatic refunds or fulfillment, absolute delivery guarantees, direct wallet proxy, and spending operations.

## 6. Business Rules

| ID | Rule |
|---|---|
| BR-EP-06-001 | One logical event per meaningful committed invoice revision; stable IDs and exact immutable snapshot. |
| BR-EP-06-002 | Corrective reorg and observation/timing changes preserve history and convey independent review/freshness flags. |
| BR-EP-06-003 | Signed HTTPS delivery uses independent scoped secrets, raw-body MAC, timestamp and key lifecycle. |
| BR-EP-06-004 | Delivery attempts are durable, bounded, asynchronous and may repeat or arrive out of order. |
| BR-EP-06-005 | Only operator-authorized scoped endpoints with validated destination/egress; no redirects or silent rerouting. |
| BR-EP-06-006 | Verified receiver inbox and action intent are idempotent; merchant rechecks current state and policy before fulfillment. |

## 7. Domain Concepts

Existing domain event journal (US-013) feeds proposed InvoiceUpdated integration event. WebhookSubscription/EndpointGeneration scope target; WebhookDelivery and DeliveryAttempt maintain state; signer and HTTP transport are outbound adapters, not domain settlement. An external receiver may maintain an inbox, high-water mark and reconciliation workflow.

| Identity | Scope / meaning |
|---|---|
| event_id | immutable logical event from one committed revision |
| event_sequence | monotonic per invoice; canonical decimal string, numeric comparison |
| revision | opaque snapshot revision compatible with EP-05 |
| delivery_id | stable event + subscription + endpoint generation delivery identity |
| attempt | durable claim/attempt number per delivery; increments on retry |

Proposed MVP event type: invoice.updated, schema_version 1. HMAC-SHA-256 proposal in US-024; immutable event payload, fresh attempt timestamp. Delivery is at-least-once attempts with bounded budget, not guaranteed receipt. Never substitute webhook for verification of latest evidence. No exact crypto/HTTP/storage library chosen.

## 8. User Stories

| ID | Title | Priority | Status |
|---|---|---|---|
| [US-023](../user-stories/US-023-publish-invoice-events.md) | Publish Invoice Events | MVP | proposed |
| [US-024](../user-stories/US-024-sign-webhooks.md) | Sign and Verify Webhook Notifications | MVP | proposed |
| [US-025](../user-stories/US-025-retry-webhook-delivery.md) | Deliver and Retry Webhook Notifications | MVP | proposed |
| [US-026](../user-stories/US-026-idempotent-webhook-processing.md) | Process Duplicate and Out-of-Order Webhooks | MVP | proposed |

## 9. Dependencies

| Epic | Reason | Blocking? |
|---|---|---|
| [EP-02](EP-02-invoice-management.md) | Invoice creation and expiry | Yes |
| [EP-03](EP-03-payment-detection-settlement.md) | Canonical accounting, corrective events, durable journal | Yes |
| [EP-04](EP-04-wallet-integration.md) | Observation readiness and verified reconciliation | Yes for actual payment events |
| [EP-05](EP-05-rest-api.md) | Authenticated invoice reconciliation query and schema compatibility | Yes for integration guide |
| EP-10 | Durable delivery persistence, secrets, clock, egress, monitoring, recovery | Before production |

Agree event schema first, then signing and delivery contracts, then receiver example. Use fake transport/clock and deterministic fixtures before isolated Regtest; actual Orchard and real reorg verification remain production gates.

## 10. Security and Privacy

Independent high-entropy signing secrets, verified TLS, raw-body MAC, freshness, scoped endpoint provisioning, destination validation and egress isolation, no redirects; bounded requests and durable idempotency. Minimize and encrypt/protect stored payloads, redact logs. No viewing/spending keys, API keys, raw deposit data or wallet/node tokens in notifications.

## 11. Risks and Open Questions

| Risk | Impact | Mitigation or decision |
|---|---|---|
| Crash between commit and delivery | Lost notification | Durable journal and idempotent fan-out |
| Lost acknowledgment | Duplicate HTTP delivery | Stable IDs, receiver inbox and stable action intent |
| Out-of-order correction | Stale Paid projection | Numeric event sequence and current GET |
| Reorg or unavailable scan | Incorrect fulfillment | Historical evidence and explicit correction/review |
| SSRF or unauthorized destination | Sensitive data/host compromise | Authorized endpoint generation, strict DNS/IP/TLS checks, egress |
| Key compromise or replay | Forged notification | Scoped secrets, rotation, raw MAC, timestamp and inbox |
| Queue exhaustion | Delayed/failed messages | Bounded fair retries, audited failure, controlled redrive |
| Provisional schema & policies | Interoperability uncertainty | Approve ADRs, reference vectors and contract tests |

## 12. Acceptance Criteria

- [ ] Four stories meet applicable criteria.
- [ ] Committed events survive restart and do not duplicate logical accounting/notification identities.
- [ ] Corrective reorg, expiry and observation/timing flags are accurately represented.
- [ ] Signed delivery and reference verification work with deterministic cross-implementation fixtures.
- [ ] Retry, exhausted queue, lost acknowledgment, ordering and SSRF failure cases pass tests.
- [ ] Integrator documentation explains historical snapshots, reconciliation and residual fulfillment risk.

## 13. Definition of Done

- [ ] Stories reviewed and implemented with applicable automated tests.
- [ ] Contract examples and reference receiver reviewed against runtime behavior.
- [ ] Security review, key lifecycle, endpoint provisioning and egress profile approved.
- [ ] Durable restart and queue recovery tested; actual Orchard/reorg gaps tracked.
- [ ] Relevant ADRs, SVG and Excalidraw synchronized; CI and code review pass.
- [ ] Alpha limitations and production gates documented.

## 14. Diagrams

![Proposed webhook delivery architecture](../../assets/diagrams/architecture/webhook-delivery.svg)

[Editable Excalidraw source](../../assets/diagrams/architecture/webhook-delivery.excalidraw)

Logical event production is atomic with domain state. Outbound delivery can retry independently; the receiver verifies, deduplicates and reconciles before order action.

## 15. References

- [Roadmap](../ROADMAP.md)
- [Glossary](../GLOSSARY.md)
- [EP-03](EP-03-payment-detection-settlement.md)
- [EP-04](EP-04-wallet-integration.md)
- [EP-05](EP-05-rest-api.md)
- [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104.html)
- [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
