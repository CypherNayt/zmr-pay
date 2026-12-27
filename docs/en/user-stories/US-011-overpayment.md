---
id: US-011
epic: EP-03
title: Handle Overpayments
status: proposed
priority: MVP
milestone: v0.2.0
language: en
source_version: 1
---

# US-011 — Handle Overpayments

## 1. User Story

**As a** merchant,  
**I want** to identify excess funds received for an invoice,  
**So that** I can reconcile the actual payment without losing or misrepresenting funds.

## 2. Context

A customer can send more than an invoice requests, deliberately or accidentally. The gateway must preserve the amount received and remain non-custodial.

## 3. Scope

Expose received and confirmed excess amounts as independent business conditions, while preserving settlement status and source deposit records.

## 4. Out of Scope

Automatic refunds, sending funds, tipping, exchanging fiat and manual dispute workflow.

## 5. Business Rules

- BR-01: For expected E, received R and confirmed C, received_excess = max(R - E, 0); confirmed_excess = max(C - E, 0). Use checked arithmetic.
- BR-02: The invoice remains Confirming if the expected amount is received but insufficiently confirmed; it becomes Paid only when C >= E. Excess amounts do not replace settlement status.
- BR-03: Never cap stored deposit totals at the expected amount. Preserve the full accounting record.
- BR-04: Overpayment requires clear disclosure to the merchant. Any refund is a separate merchant-controlled action outside ZMR Pay. Recompute amounts after a reorg.

## 6. Domain Model

SettlementSummary adds received_excess and confirmed_excess. Optional domain events record transitions and amount changes, with delivery defined in EP-06.

### Invariants

- INV-01: Excess is non-negative and confirmed excess <= received excess.
- INV-02: Detecting excess never authorizes spending.
- INV-03: A reorg may reduce or eliminate the excess.

## 7. Acceptance Criteria

- [ ] AC-01: A 7 ZMR confirmed deposit on a 5 ZMR invoice yields Paid and 2 ZMR confirmed excess, with the full 7 ZMR retained.
- [ ] AC-02: A 7 ZMR received deposit below threshold yields Confirming, 2 ZMR received excess and zero confirmed excess.
- [ ] AC-03: If a reorg removes an excess deposit, recompute both totals without initiating a refund.

## 8. BDD Scenarios

```gherkin
Feature: Handle Overpayments

  Scenario: Confirmed overpayment (AC-01)
    Given an invoice for 5 ZMR
    When 7 ZMR is confirmed
    Then settlement is Paid
    And confirmed excess is 2 ZMR
    And confirmed total is 7 ZMR

  Scenario: Unconfirmed excess (AC-02)
    Given an invoice for 5 ZMR
    When a canonical 7 ZMR deposit has 1 confirmation below the threshold
    Then settlement is Confirming
    And received excess is 2 ZMR
    And confirmed excess is zero

  Scenario: Excess removed by reorganization (AC-03)
    Given an invoice for 5 ZMR with 7 ZMR confirmed in distinct deposits
    When a reorganization removes a 2 ZMR deposit
    And the remaining 5 ZMR still meets threshold
    Then confirmed excess becomes zero
    And settlement is Paid
    And no refund is initiated
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Exact, under and overpayment arithmetic | AC-01–02 |
| Application | Reconciliation without spending capability | AC-03 |
| Integration | Canonical snapshot replacement | AC-03 |

## 10. Implementation Tasks

- [ ] Review the domain rules and resolve blocking questions.
- [ ] Write failing tests with synthetic observations and deterministic chain state.
- [ ] Implement the minimum behavior.
- [ ] Refactor; run tests, formatting and lint.
- [ ] Verify applicable real wallet and storage contracts before release.

## 11. Security & Privacy

Do not leak refund destinations or implement spending. Never let a forged excess notification trigger a fund movement.

## 12. Dependencies

US-001, US-008, US-009, US-012, US-013.

## 13. Open Questions

Decide merchant review UX and overpayment event names in EP-06. No automatic refund in the MVP.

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
