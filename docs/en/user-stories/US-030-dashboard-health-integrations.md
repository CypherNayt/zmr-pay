---
id: US-030
epic: EP-07
title: Monitor Synchronization and Integrations
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# US-030 — Monitor Synchronization and Integrations

## 1. User Story

**As a** merchant,  
**I want** to understand wallet synchronization and integration delivery health from the dashboard,  
**So that** I can identify stale payment evidence or failed notifications and know when to contact the operator.

## 2. Context

EP-04 guards settlement with coherent node and wallet observations. EP-06 defines independent webhook delivery lifecycle. EP-05 API auth does not define public management endpoints; the alpha provisioning/revocation/redrive workflow is operator-controlled. Dashboard must not invent controls or expose infrastructure credentials.

## 3. Scope

Proposed Integrations & Health screen: show merchant-visible observation status (current, catching up, stale, unavailable, recovering as mapped by EP-04), verified node tip and wallet scanned height when coherent, lag only when both comparable network/evidence values are known, last successful scan/as-of and network label, safe diagnostic category, and explicit unknown state. Separate infrastructure/observation health from invoice settlement and delivery health. A merchant cannot trigger rescan or wallet changes from this page.

Show read-only integration summary for owned endpoint generations: redacted endpoint label (not credential-bearing URL), enabled/disabled, last delivery attempt and result, pending/retry-scheduled/failed counts, sanitized categories and last successful acknowledgment. Show credential metadata label/scope/status only if specifically authorized; no secret values, verifiers, raw signatures, tokens or node config. Configuration workflows initially point to documented local operator provisioning/rotation/revocation/redrive process. Optional operator controls require a separate reviewed privileged server contract and explicit confirmation/audit; not implemented or assumed by this story. No test callback to arbitrary URLs.

Provide explicit refresh and bounded polling, show last refresh and last successful observation separately. Polling reads stored health data, never synchronously triggers wallet scan or RPC on browser opening. Define safe action guidance: waiting for catch-up, do not use stale data for fulfillment, contact operator if failed delivery or prolonged outage.

## 4. Out of Scope

Wallet key/wallet seed management, public integration management API, exposing or editing RPC endpoints, direct rescan, restart or mining controls, unrestricted webhook test sends, remote operator shell, public health endpoint, auto-redrive from UI.

## 5. Business Rules

- BR-01: Expose sanitized scoped health projection through authenticated server; backend determines comparability, availability, recovery and readiness. No direct browser connectivity to wallet/node/private callbacks.
- BR-02: Calculate lag only if verified wallet scanned height and comparable canonical tip are present in same network and coherent context; unknown otherwise, never clamp an invalid comparison to zero and claim healthy.
- BR-03: Show observation readiness separately from settlement and transport delivery. Last delivery 2xx is acknowledgment only, not payment or business fulfillment proof.
- BR-04: Reflect stale/unavailable/historical data explicitly with last-success and refresh timestamps; preserve previous data only with label. Avoid unbounded polling; no synchronous scan or mutation.
- BR-05: Read-only metadata is default; sensitive operator actions remain out of scope until separate role/authorization/CSRF/audit contract. No public controls for rotation, endpoint changes, redrive or test sends.
- BR-06: Enforce merchant scope and permissions on integration rows and credential metadata; omit secrets/raw URLs/raw RPC errors. Accessible diagnostics and plain-language next steps.

## 6. Domain Model

Proposed MerchantHealthView, IntegrationSummaryView, ObservationReadiness projection and DeliveryStatusCounts. Backend uses US-017/018 and US-025 persisted evidence, not frontend-calculated settlement.

### Invariants

- INV-01: Healthy/current label requires verified evidence, not simple HTTP connectivity.
- INV-02: Payment and delivery health cannot override invoice state.
- INV-03: No sensitive operator credentials or privileged actions through merchant view.

## 7. Acceptance Criteria

- [ ] AC-01: Merchant sees correct comparable heights, lag, network, freshness and last successful observation; absent/mismatched evidence shows unknown or unavailable.
- [ ] AC-02: Catching-up, unavailable or recovery state is explicit and does not authorize new settlement; refresh does not invoke scan.
- [ ] AC-03: Webhook delivery and retry/exhausted states appear independently from invoice settlement and acknowledgment is not called fulfillment.
- [ ] AC-04: Unauthorized metadata is hidden and server-denied; no keys, bearer tokens, raw endpoints or unsafe mutation controls exist.
- [ ] AC-05: Refresh, polling, error and session expiry behave safely, with accessible status and documented operator next steps.

## 8. BDD Scenarios

```gherkin
Feature: Monitor synchronization and integrations

  Scenario: Comparable current scan (AC-01)
    Given coherent Regtest heights of node 125 and wallet 123
    When the merchant opens health
    Then the backend-reported comparable lag is 2 blocks
    And readiness still follows the validated observation policy

  Scenario: Missing evidence and recovery (AC-01, AC-02)
    Given the wallet height is unavailable or from another network
    When health is displayed
    Then lag is unknown and observation is not marked current
    And a refresh does not start a wallet scan

  Scenario: Delivery failure independent of payment (AC-03)
    Given an invoice is Paid and one webhook has exhausted retries
    When integration health is shown
    Then the delivery shows Failed and the invoice state is unchanged
    And HTTP acknowledgment is not labeled fulfilled

  Scenario: Protected configuration (AC-04)
    Given merchant A lacks operator permission
    When A requests another merchant's integration metadata or a privileged action
    Then the server denies access
    And no endpoint, signing key, wallet token or raw error is leaked

  Scenario: Accessible refresh failure (AC-05)
    Given an earlier health view exists and a later refresh fails
    When the screen updates
    Then the earlier values are labeled historical with last successful time
    And an accessible error and operator guidance are shown
    When the session expires
    Then polling stops and private data is removed
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Health state mapping, comparable lag, sanitized metadata | AC-01–04 |
| Application | Scoped read projections, no mutation and current/historical distinction | AC-01–05 |
| UI integration | Polling cancellation, auth expiry, error and diagnostic states | AC-02–05 |
| E2E | Fake node/wallet recovery and webhook failure; operator least privilege | AC-01–05 |

## 10. Implementation Tasks

- [ ] Agree safe health fields, scopes, freshness mapping and metadata read API.
- [ ] Write no-mutation tests and scoped diagnostics fixtures.
- [ ] Build read-only integration and health views with explicit refresh/polling boundaries.
- [ ] Review security, accessibility, operator instructions and no-secrets tests.

## 11. Security & Privacy

Do not render raw node URLs, cookies, wallet paths, tokens, webhook URLs with sensitive path, or credential secrets. No browser access to local RPC. Server owns permissions and diagnostic filtering. Operator provisioning stays on previously reviewed trusted local channel until new management workflows are designed.

## 12. Dependencies

US-015–018, US-021, US-024–026, US-027, EP-10. New scoped diagnostic and integration metadata contract required. Operator action workflows deferred pending reviewed authorization.

## 13. Open Questions

Decide which nonsecret health fields, safe categories and integration credential metadata are permitted; thresholds, poll rate, public/private deployment model, operator workflow and retention policy. No privileged management endpoint is implied.

## 14. Definition of Done

- [ ] All acceptance criteria and applicable failure scenarios pass.
- [ ] Relevant unit, application and integration and accessibility tests pass.
- [ ] Formatting, lint and CI pass.
- [ ] Security and privacy review is complete; deferred work is tracked.
- [ ] Dashboard contracts, ADRs and relevant diagrams are aligned.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-07](../epics/EP-07-merchant-dashboard.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)
- [EP-04](../epics/EP-04-wallet-integration.md)
- [EP-06](../epics/EP-06-webhook-notifications.md)
