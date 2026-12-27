---
id: US-010
epic: EP-03
title: Handle Partial Payments
status: proposed
priority: MVP
milestone: v0.2.0
language: en
source_version: 1
---

# US-010 — Handle Partial Payments

## 1. User Story

**As a** merchant,  
**I want** to track installments against an invoice,  
**So that** customers can complete an underfunded invoice without losing prior payments.

## 2. Context

Multiple deposits may pay one invoice. Both received and confirmed totals are needed because installments can have different confirmation depths.

## 3. Scope

Account for distinct deposits, derive the underpayment condition and return outstanding amounts.

## 4. Out of Scope

Recurring billing, scheduled installments, payment reminders, refunds, fiat exchange and late-payment fulfillment.

## 5. Business Rules

- BR-01: Use checked sums of unique canonical deposits. Partial means 0 < received < expected; a confirmed partial amount still leaves the invoice PartiallyPaid.
- BR-02: Define outstanding_received = max(expected - received, 0) and outstanding_confirmed = max(expected - confirmed, 0). Do not use a signed or floating-point balance.
- BR-03: If received reaches expected but confirmed has not, settle as Confirming; settle as Paid only under US-009.
- BR-04: Retain partial funds if the deadline passes; continued observation and late flags follow US-014.

## 6. Domain Model

SettlementSummary exposes received, confirmed and both outstanding amounts. The invoice aggregate or accounting service applies the deterministic US-009 state table.

### Invariants

- INV-01: Partial deposits cannot trigger Paid until confirmed total reaches expected.
- INV-02: Each outstanding amount is non-negative.
- INV-03: The same deposit cannot contribute twice.

## 7. Acceptance Criteria

- [ ] AC-01: For a 5 ZMR invoice with a 2 ZMR confirmed deposit, received and confirmed are 2 ZMR, both outstanding amounts are 3 ZMR, and status is PartiallyPaid.
- [ ] AC-02: A separate 3 ZMR deposit with insufficient confirmations changes status to Confirming and leaves confirmed outstanding at 3 ZMR; when it qualifies status becomes Paid.
- [ ] AC-03: An expired underfunded invoice preserves its totals and continues observation.

## 8. BDD Scenarios

```gherkin
Feature: Handle Partial Payments

  Scenario: Confirmed partial deposit (AC-01)
    Given a 5 ZMR invoice
    When a 2 ZMR deposit is confirmed
    Then settlement is PartiallyPaid
    And received outstanding is 3 ZMR
    And confirmed outstanding is 3 ZMR

  Scenario: Final installment awaiting confirmations (AC-02)
    Given a 5 ZMR invoice with 2 ZMR confirmed
    When a different canonical deposit of 3 ZMR is detected below threshold
    Then settlement is Confirming
    And received outstanding is zero
    And confirmed outstanding is 3 ZMR
    When the second deposit reaches the threshold
    Then settlement is Paid
    And confirmed outstanding is zero

  Scenario: Partial invoice expires (AC-03)
    Given an invoice with a confirmed partial payment
    When the expiry deadline is reached
    Then the partial payment remains recorded
    And the invoice remains eligible for observation
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Boundary totals and outstanding arithmetic | AC-01–02 |
| Application | Multiple distinct deposits and expiry independence | AC-01–03 |
| End-to-end | Two Regtest installments | AC-02 |

## 10. Implementation Tasks

- [ ] Review the domain rules and resolve blocking questions.
- [ ] Write failing tests with synthetic observations and deterministic chain state.
- [ ] Implement the minimum behavior.
- [ ] Refactor; run tests, formatting and lint.
- [ ] Verify applicable real wallet and storage contracts before release.

## 11. Security & Privacy

Do not falsely mark an underfunded invoice as paid; do not demand a second payment solely because existing deposits are still confirming.

## 12. Dependencies

US-001, US-007, US-008, US-009, US-013. US-014 handles lateness.

## 13. Open Questions

Decide whether user-facing outstanding amounts require both values or labels distinguishing the two; API representation is deferred to EP-05.

## 14. Definition of Done

- [ ] Acceptance criteria and applicable failure tests pass.
- [ ] Regtest integration evidence is recorded where required; production Orchard and recovery gaps are tracked.
- [ ] Formatting, lint and tests pass.
- [ ] Relevant ADRs, glossary and diagrams are reconciled.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-03](../epics/EP-03-payment-detection-settlement.md)
- [EP-02](../epics/EP-02-invoice-management.md)
- [Domain glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
