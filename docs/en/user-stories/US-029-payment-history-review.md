---
id: US-029
epic: EP-07
title: Review Payment History and Corrections
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# US-029 — Review Payment History and Corrections

## 1. User Story

**As a** merchant,  
**I want** to review payment history and corrective events for my invoices,  
**So that** I can reconcile deposits and recognize when payment evidence changes or needs review.

## 2. Context

EP-03 records canonical deposits, orphan observations, timing, revisions and corrective events. EP-06 delivers immutable historical invoice updates. The dashboard should explain what happened with minimal sensitive data, not imitate a spending wallet or infer an unconditional fulfillment decision.

## 3. Scope

Proposed Activity page and invoice detail timeline: scoped, bounded pages of committed invoice-related events and optionally minimal deposit summaries. Show invoice reference, occurrence time (event creation/observation time labeled separately from inclusion), received/confirmed amount, confirmation threshold and deposit confirmation depth only if verified as-of, canonical state (canonical/orphaned or unavailable when appropriate), independent settlement/expiry/timing/review and current vs historical evidence. Show reason labels for detected payment, confirmation change, verified reorg correction, late/unknown timing and availability changes; retain old paid history and show corrected latest state, never silently hide orphaned evidence.

Filters: invoice ID, date range on event occurrence (explicit UTC/display-zone), event type/reason and review status where backend supports it. Stable deterministic ordering with unique event identity as tie-breaker, opaque scoped cursor and pinned snapshot or documented refresh reset; no duplicates or omitted records during pagination under concurrent events. Timeline ordering by verified event sequence within one invoice, not wall-clock alone. Distinguish canonical deposit accounting from notification delivery (a webhook acknowledgment is not payment confirmation). No raw memos, customer identity, raw cursor internals or export for MVP of this epic. TxID or explorer link optional only after approved privacy/ownership/network policy; no automatic external link lookup or images.

## 4. Out of Scope

Full wallet transaction ledger, spending balances, withdrawable balance, tax reporting or CSV export, automatic refunds, custody, automated fulfillment or reversal of shipped orders, public explorer lookup by default.

## 5. Business Rules

- BR-01: Only committed events/deposits belonging to authorized merchant/network/invoice may be retrieved; use new scoped read contract. Imported watch-wallet unrelated outputs are not merchant invoice history.
- BR-02: Display exact amounts and confirmation evidence from backend. A txid alone is not deposit identity; do not treat multiple output rows or repeated webhook delivery as additional credits.
- BR-03: Historical timeline entries are immutable; corrected latest state may reverse Paid. Show correction reason and prior/new settlement explicitly; stale/unavailable evidence never proves no payment.
- BR-04: Keep inclusion timestamp, event occurrence and expiry semantics separate. Late/unknown timing displays review-required independent of confirmed funds; no arrival estimate from event notification time.
- BR-05: Paginate deterministic scoped snapshots; preserve filters, reset safely on refresh and discard superseded responses. Distinguish empty verified history from unavailable/partial history.
- BR-06: Text status, keyboard-accessible filters and timeline, clear screen reader labels, optional refresh; no relying on color to communicate corrective risk.

## 6. Domain Model

Proposed InvoiceActivityQuery, InvoiceActivityPage, InvoiceEventView and minimal DepositObservationView; durable domain event records, DepositId and snapshot revisions remain authoritative. UI projection and transport delivery audit are separate.

### Invariants

- INV-01: No duplicate credit or history mutation from presentation.
- INV-02: Correction remains visible even when old event reported Paid.
- INV-03: No cross-merchant evidence or external lookup leakage.

## 7. Acceptance Criteria

- [ ] AC-01: Merchant can review a paginated payment timeline with exact amounts, known confirmation evidence, timestamps and status, only for owned invoices.
- [ ] AC-02: Multiple distinct outputs and repeated observations/deliveries do not inflate totals or duplicate one logical history event.
- [ ] AC-03: Verified reorg displays corrective timeline entry and current revised settlement while retaining historical Paid; unknown freshness labeled.
- [ ] AC-04: Expired and late/unknown timing display separate review indicators; event occurrence is never misrepresented as exact payment arrival.
- [ ] AC-05: Filters, pagination and refresh handle concurrent updates with consistent ordering and accessible empty/error states; unauthorized records never appear.

## 8. BDD Scenarios

```gherkin
Feature: Review payment history and corrections

  Scenario: Review an owned invoice timeline (AC-01)
    Given merchant A owns an invoice with a verified credited deposit
    When A opens the Activity page
    Then amounts, event times and confirmation evidence match the scoped backend view

  Scenario: Distinct outputs and duplicate observation (AC-02)
    Given two canonical deposits share a transaction ID but have distinct output indexes
    And one observation was replayed
    When the invoice history is shown
    Then each distinct deposit is accounted for once
    And duplicate webhook delivery does not appear as another credit

  Scenario: Correct prior Paid (AC-03)
    Given a previous revision reported Paid
    When verified reconciliation commits a Confirming revision
    Then the timeline retains the historical Paid event
    And a distinct corrective entry and revised settlement are shown

  Scenario: Late or unknown payment timing (AC-04)
    Given a confirmed expired invoice has Unknown timing
    When a merchant reviews its history
    Then financial Paid and Expired are displayed independently
    And review required is visible without a false exact arrival time

  Scenario: Secure pagination and refresh (AC-05)
    Given a scoped timeline has multiple pages and new events arrive
    When the merchant moves to the next page of the pinned result
    Then no page boundary duplicates or omits existing snapshot events
    When the merchant refreshes the timeline
    Then newer events are presented under the new snapshot
    And an unauthorized cursor cannot access another merchant's records
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Timeline mapping, exact amounts and distinct status/time semantics | AC-01–04 |
| Application | Scoped history, cursor and correction snapshot semantics | AC-01–05 |
| UI integration | Reorder, stale/empty/error states, filters, keyboard | AC-03–05 |
| E2E | Regtest payment and controlled reorg fixture; real reorg before production | AC-01–04 |

## 10. Implementation Tasks

- [ ] Agree minimal merchant-visible data, event and deposit read projection, cursor contract.
- [ ] Write scope and deterministic page/correction tests.
- [ ] Implement timeline, filters and detail mapping with no accounting logic.
- [ ] Review privacy, accessibility and historical/current status distinctions.

## 11. Security & Privacy

Shielded payment data is sensitive. Render only authorized merchant-attributed records, minimize ledger detail, never request remote explorer automatically or expose raw memos. No third-party tracking. Safe output escaping for all external data and no-store responses.

## 12. Dependencies

US-003, US-008–014, US-017–018, US-020–021, US-023–026, US-027–028; EP-10 durable event/deposit projections.

## 13. Open Questions

Review whether to expose minimal deposit IDs/TxIDs and explorer links, snapshot pagination, retention and review visibility. Export/audit workflows and merchant fulfillment decisions remain separate.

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
- [EP-03](../epics/EP-03-payment-detection-settlement.md)
- [EP-06](../epics/EP-06-webhook-notifications.md)
