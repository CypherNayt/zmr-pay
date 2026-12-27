---
id: US-012
epic: EP-03
title: Handle Blockchain Reorganizations
status: proposed
priority: MVP
milestone: v0.2.0
language: en
source_version: 1
---

# US-012 — Handle Blockchain Reorganizations

## 1. User Story

**As a** merchant,  
**I want** to reconcile invalidated deposits and lost confirmations,  
**So that** my invoice status remains consistent with the accepted canonical chain.

## 2. Context

A previously observed block may be replaced. The wallet cursor includes a block hash, but cursor invalidation behavior and available Regtest reorg controls have not yet been validated. Paid is a reversible business decision.

## 3. Scope

Detect divergence from the last committed checkpoint, reconcile previously observed deposits against a coherent canonical snapshot, recompute invoice state and record corrective events.

## 4. Out of Scope

Creating an alternative consensus protocol, guarantee of irreversible finality, reversing external delivery of goods, automatic refunds.

## 5. Business Rules

- BR-01: Verify persisted checkpoints using both height and hash or an equivalent verified adapter contract. A mismatch or cursor invalidation requires recovery; stop advancing the cursor and mark observation unavailable.
- BR-02: Recover from a verified common ancestor or perform a full rescan from an appropriate safe starting point. Do not treat a missing item on a paginated or incomplete response as an orphan.
- BR-03: Retain orphaned observations for audit, removing them from canonical totals only after verified reconciliation. Re-inclusion of the same DepositId updates its canonical location without creating another credit.
- BR-04: Recompute all affected totals, confirmation depths, excess and lateness from the new chain before accepting a current state. Paid can revert to Confirming, PartiallyPaid or Pending.
- BR-05: Commit reconciliation, checkpoint and corrective domain events atomically; preserve prior state as historical when recovery is incomplete. Never silently discard a previously paid event or claim that external fulfillment has been undone.

## 6. Domain Model

ChainCheckpoint, Deposit canonical state, ReconciliationService and durable event records. PaymentObserver and storage contracts must provide verified recovery evidence. Corrective events refer to the invoice state revision and former state.

### Invariants

- INV-01: Canonical totals exclude removed outputs and count reincluded outputs once.
- INV-02: Cursor advances only after successful atomic reconciliation.
- INV-03: No settlement is newly authorized from an incomplete or conflicting chain view.

## 7. Acceptance Criteria

- [ ] AC-01: When a previously confirmed deposit disappears in a verified replacement chain, its amount is removed and Paid may revert to Pending; a corrective event is recorded.
- [ ] AC-02: If an output is reincluded at a later height, update its block evidence and recompute confirmations without double counting.
- [ ] AC-03: A canonical deposit that loses confirmations changes Paid to Confirming when the confirmed total falls below expected.
- [ ] AC-04: If recovery is incomplete or fails before commit, retain the previous checkpoint and historical snapshot, signal stale/unavailable, and retry safely.

## 8. BDD Scenarios

```gherkin
Feature: Handle Blockchain Reorganizations

  Scenario: Previously paid output is orphaned (AC-01)
    Given a 5 ZMR invoice marked Paid from a single deposit
    When a verified replacement chain excludes the deposit
    Then its canonical received and confirmed totals are zero
    And settlement is Pending
    And a corrective transition is recorded

  Scenario: Re-inclusion (AC-02)
    Given an observed deposit was included at height 105
    When a verified replacement chain includes the same DepositId at height 120
    Then the deposit has its new canonical inclusion location
    And its amount is counted once

  Scenario: Lost confirmations (AC-03)
    Given a 5 ZMR invoice has 5 ZMR confirmed at threshold 21
    When a coherent replacement chain reduces the deposit depth to 3
    Then received remains 5 ZMR
    And confirmed is zero
    And settlement is Confirming

  Scenario: Recovery interrupted (AC-04)
    Given a committed checkpoint and invoice snapshot
    When reconciliation fails before commit
    Then the previous checkpoint remains committed
    And observation availability is reported as unavailable
    And the previous snapshot is explicitly historical
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Canonical state replacement and settlement reversal | AC-01–03 |
| Application | Fault injection, incomplete pages, checkpoint mismatch and retry | AC-01–04 |
| Integration | Verified storage atomicity and real reorg or controlled chain fixtures | AC-01–04 |

## 10. Implementation Tasks

- [ ] Review the domain rules and resolve blocking questions.
- [ ] Write failing tests with synthetic observations and deterministic chain state.
- [ ] Implement the minimum behavior.
- [ ] Refactor; run tests, formatting and lint.
- [ ] Verify applicable real wallet and storage contracts before release.

## 11. Security & Privacy

Fail closed on divergence. A fork or malformed checkpoint must never silently credit or remove a deposit. Corrective notifications are essential for merchants even though ZMR Pay cannot undo external fulfillment.

## 12. Dependencies

US-003, US-008, US-009, US-013, US-014 form a cohesive reconciliation capability. EP-04 provides recovery evidence; EP-06 delivers corrective events. Proposed ADR-0009.

## 13. Open Questions

Verify node/wallet RPC reorg and cursor semantics, safe rescan point, available Regtest reorg mechanism and finality limits. If real reorg automation is unavailable, fixture coverage is useful but does not close the production validation gap.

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
