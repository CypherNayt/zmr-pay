---
id: US-033
epic: EP-08
title: Track Payment Progress and Expiration
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# US-033 — Track Payment Progress and Expiration

## 1. User Story

**As a** customer,  
**I want** to follow payment observation, confirmation progress and the invoice deadline,  
**So that** I can distinguish an unobserved transfer from a partial or confirmed payment and know when to wait.

## 2. Context

EP-03 defines canonical received and confirmed amounts and independently tracks expiry/timing; mempool-only observations are not credited. EP-04 defines coherent observer readiness. A frontend countdown and polling are display tools, not sources of financial truth.

## 3. Scope

Proposed checkout status projection: expected_amount_zatoshis, received_amount_zatoshis, confirmed_amount_zatoshis, missing_received_zatoshis, confirmation_threshold, settlement (Pending, PartiallyPaid, Confirming, Paid), expiration (Open/Expired), review_required, timing summary, observation status/as_of, opaque snapshot revision and server_now/expires_at. Amounts canonical nonnegative decimal strings; missing received amount computed on backend, never negative. Optional confirmation depth only for a specifically labeled verified deposit or a server-defined aggregate that cannot mislead for multiple deposits; display threshold and confirmed amount for multiple deposits instead of a single fabricated progress count. No raw deposit identities, memos or full history needed on customer view.

Countdown uses trusted server current time plus monotonic elapsed local time for display, resynchronized on refresh, clamp to zero; on local deadline stop offering payment instructions immediately and request authoritative state. Do not assume expiration means no funds or create a replacement. Poll a bounded read endpoint with explicit refresh, backoff/jitter on failure, stop when page hidden or authorization revoked, resume on visibility. Proposed interval 10–15s while visible subject to operator capacity; no synchronous wallet scan in polling. Abort or discard superseded responses and protect against mixing grants/revisions; opaque revision is not numeric; server must supply a coherent current snapshot and documented freshness checks. Do not cache private status in service worker or local storage.

State guidance: Pending current = no canonical funds observed yet (not proof none sent); PartiallyPaid = received less than expected; Confirming = received >= expected, confirmed < expected; Paid = confirmed >= expected for coherent current view, still reversible. Expiration and review overlay these statuses. Stale/unavailable: show historical view only with as-of and warning, not new settlement or amount-to-resend. Keep browsing status available while grant active after Paid or expiry; lower polling rate on settled/expired if approved, do not claim finality.

## 4. Out of Scope

Mempool credits, live transaction broadcast detection not supported by backend, direct wallet/node polling, promising exact confirmation waiting time, auto-expiry on client as authoritative rule, forced redirect or automatic payment retry.

## 5. Business Rules

- BR-01: Render backend settlement and independent expiry/timing/freshness; current Paid requires fresh coherent backend evidence. Do not compute settlement in browser.
- BR-02: Never treat unobserved payment, stale snapshot or missing response as proof of non-payment. Use safe wait/check wallet guidance, no prompt to resend.
- BR-03: For multiple deposits show exact received and confirmed totals and required threshold; one count never represents all deposits unless backend defines validated semantics. Use exact amount strings; no floating-point amount operations.
- BR-04: Countdown is advisory server-synchronized display; reaching zero disables instructions and refreshes authoritative status. Expiry does not cancel blockchain address/deposits or alter access grant lifetime.
- BR-05: Poll only authorized scoped bounded read endpoint; bounded retries/backoff and no synchronous scans. On expiry of grant or scope change abort polling and clear data. Discard out-of-order/superseded responses from older requests and never compare opaque revisions numerically.
- BR-06: Accessible status labels, text plus non-color indicators, polite live announcements for meaningful changes (not every timer tick), explicit last checked/as-of and refresh/error actions.

## 6. Domain Model

CheckoutStatusView, ObservationAvailability, SettlementStatus, ExpirationStatus, timing/review indicator, server Clock DTO and PollingController. Reconciliation belongs to EP-03/04; browser only displays a coherent status.

### Invariants

- INV-01: No stale or unobserved representation implies current Paid or unpaid certainty.
- INV-02: Countdown cannot mutate invoice or stop observation.
- INV-03: Polling cannot create addresses, call wallet RPC directly or access other invoices.

## 7. Acceptance Criteria

- [ ] AC-01: Current coherent snapshots map Pending, PartiallyPaid, Confirming and Paid, exact amounts and independent expiry/observation indicators correctly.
- [ ] AC-02: Multiple deposits with different depths show verified confirmed amount and threshold without misleading single progress count; mempool-only or unobserved transfer is not credited.
- [ ] AC-03: Countdown displays server-derived remaining time, disables instructions at deadline and requests authoritative status; expired invoice may still receive funds.
- [ ] AC-04: Polling handles timeout, stale evidence, delayed/out-of-order responses, hidden tab and expired grant without false zero or wrong-invoice leakage.
- [ ] AC-05: Responsive, keyboard and assistive-technology UX shows text state, as-of, wait guidance and meaningful announcements; refresh never triggers wallet scan.

## 8. BDD Scenarios

```gherkin
Feature: Track checkout payment progress and expiration

  Scenario: Current payment lifecycle (AC-01)
    Given a current invoice for 5 ZMR
    When backend snapshots report received 0 then 2 then 5 and confirmed 0 then 5
    Then the UI shows Pending, PartiallyPaid, Confirming and Paid as supplied
    And expiry and review fields remain separate

  Scenario: Deposits have unequal confirmation depths (AC-02)
    Given 3 ZMR is confirmed and 2 ZMR is canonical but below threshold
    When checkout displays the current 5 ZMR invoice
    Then it shows received 5 ZMR and confirmed 3 ZMR
    And does not invent a single confirmation count for all deposits

  Scenario: Transfer not yet observed (AC-02)
    Given the payer's own wallet may show a broadcast transfer
    And the observer has no canonical deposit
    When checkout shows Pending
    Then it states no canonical payment has been observed yet
    And does not state that no transfer was sent

  Scenario: Deadline boundary (AC-03)
    Given server remaining time is one second
    When the advisory countdown reaches zero
    Then further payment instructions are disabled
    And a scoped authoritative status refresh is requested
    And the invoice remains observable for late deposits

  Scenario: Stale or superseded response (AC-04)
    Given an older status request is delayed while a newer request reports unavailable observation
    When the older response arrives late
    Then it cannot replace the latest authorized display
    And no new Paid claim or fabricated zero is shown

  Scenario: Accessible bounded refresh (AC-05)
    Given a customer uses a screen reader and keyboard
    When a meaningful status change is received
    Then the update is announced without announcing every timer tick
    And refresh reads the scoped snapshot without initiating a wallet scan
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Status mapping, exact strings, advisory timer and request lifecycle | AC-01–05 |
| Application | Scoped coherent status projection and no side effects | AC-01–04 |
| UI integration | Polling/backoff, hidden tab, stale response, grant expiry, accessibility | AC-01–05 |
| E2E | Regtest payment/confirmation progression and controlled unavailable/reorg fixture | AC-01–04 |

## 10. Implementation Tasks

- [ ] Approve minimal status DTO, clock/sample and read consistency contract.
- [ ] Write status, clock boundary and async race tests.
- [ ] Implement bounded scoped polling and independent countdown/eligibility display.
- [ ] Run accessibility, visibility, stale/error and actual chain fixture tests.

## 11. Security & Privacy

Status queries expose only one invoice through valid grant. Limit polling to protect availability, avoid identifying device/customer via telemetry, and never leak node heights/details beyond approved projection. Clear data on access loss, no third-party resources or persistent sensitive cache.

## 12. Dependencies

US-007–014, US-017–018, US-020, US-031–032; EP-10 durable status/read projection. EP-07 shares exact formatter and accessibility standards.

## 13. Open Questions

Approve server_now sampling/clock skew behavior, polling interval/capacity, current/stale semantics, optional confirmation-depth contract for one vs many deposits and grant lifetime. No guaranteed confirmation ETA.

## 14. Definition of Done

- [ ] All acceptance criteria and applicable failure scenarios pass.
- [ ] Relevant unit, application and integration and accessibility tests pass.
- [ ] Formatting, lint and CI pass.
- [ ] Security and privacy review is complete; deferred work is tracked.
- [ ] Checkout contracts, ADRs and relevant diagrams are aligned.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-08](../epics/EP-08-customer-checkout.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)
- [US-009](US-009-track-confirmations.md)
- [US-014](US-014-late-payment.md)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
