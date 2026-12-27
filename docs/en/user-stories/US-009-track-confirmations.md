---
id: US-009
epic: EP-03
title: Track Payment Confirmations
status: proposed
priority: MVP
milestone: v0.2.0
language: en
source_version: 1
---

# US-009 — Track Payment Confirmations

## 1. User Story

**As a** merchant,  
**I want** to know when an invoice has sufficient confirmed funds,  
**So that** I can act on verified settlement according to a documented policy.

## 2. Context

In the Regtest experiment the deposit at block 105 had one confirmation at height 105 and 21 at height 125. The wallet supports minconf. The production threshold and finality policy remain subject to review.

## 3. Scope

Compute received and confirmed totals from a coherent canonical snapshot and derive settlement status. Use an explicit per-invoice threshold; proposed MVP default is 21 for validation scenarios.

## 4. Out of Scope

Delivery of webhooks (EP-06), very-large-payment policy, reversibility of external goods fulfillment, automatic refunds.

## 5. Business Rules

- BR-01: For canonical inclusion height h and verified tip H with H >= h, confirmations = H - h + 1. Hash membership must be verified; height alone is insufficient.
- BR-02: For a positive threshold T, received R is the sum of unique canonical deposits (at least one confirmation); confirmed C is the sum of those with confirmations >= T. Both sums are checked.
- BR-03: For expected E > 0, derive Pending if R = 0; PartiallyPaid if 0 < R < E; Confirming if R >= E and C < E; Paid if C >= E. Overpayment and expiration remain separate indicators.
- BR-04: Propose storing the applicable threshold with the invoice so changes affect future invoices unless explicitly migrated. For tests use T = 21; this does not assert irreversible finality or a universal safe threshold.
- BR-05: A current Paid decision requires complete, fresh, canonical evidence. A stale snapshot remains historical with explicit observation status. Reevaluate existing records as blocks advance; a new-deposits cursor alone cannot refresh earlier deposits.

## 6. Domain Model

ConfirmationPolicy, ChainSnapshot and SettlementSummary (expected/received/confirmed amounts and SettlementStatus). Reconciliation obtains consistent scan/tip evidence from EP-04, not from domain network calls.

### Invariants

- INV-01: 0 <= C <= R within a snapshot.
- INV-02: An invoice is Paid exactly when C >= E for a valid current snapshot.
- INV-03: Status changes may be reversed by a reorg under US-012.

## 7. Acceptance Criteria

- [ ] AC-01: A deposit at height 105 has 1 confirmation at tip 105, 20 at tip 124 and 21 at tip 125; a fully funded invoice is Confirming until the threshold and then Paid.
- [ ] AC-02: Amounts from multiple deposits qualify independently; only their confirmed sum can settle the invoice.
- [ ] AC-03: Reject invalid threshold, impossible height, wrong block membership or invalid totals; no new settlement on missing or stale evidence.
- [ ] AC-04: Advancing the verified tip reevaluates previously recorded deposits even when no new output arrives.

## 8. BDD Scenarios

```gherkin
Feature: Track Payment Confirmations

  Scenario Outline: Confirmation boundary (AC-01, AC-04)
    Given an invoice for 5 ZMR with threshold 21
    And its canonical deposit of 5 ZMR was included at height 105
    When a complete verified snapshot has tip <tip>
    Then the deposit has <confirmations> confirmations
    And the invoice settlement is <status>
    Examples:
      | tip | confirmations | status     |
      | 105 | 1             | Confirming |
      | 124 | 20            | Confirming |
      | 125 | 21            | Paid       |

  Scenario: Mixed confirmation depths (AC-02)
    Given a 5 ZMR invoice with threshold 21
    And a 3 ZMR canonical deposit with 21 confirmations
    And a 2 ZMR canonical deposit with 1 confirmation
    When settlement is calculated
    Then received is 5 ZMR
    And confirmed is 3 ZMR
    And settlement is Confirming

  Scenario Outline: Reject unsafe evidence (AC-03)
    Given a settlement evaluation with <problem>
    When a decision is requested
    Then no new Paid decision is emitted
    Examples:
      | problem |
      | threshold zero |
      | inclusion height above tip |
      | mismatched canonical block hash |
      | stale observation |
      | arithmetic overflow |

  Scenario: No new deposits (AC-04)
    Given a recorded 5 ZMR deposit at height 105 and a 5 ZMR invoice
    And a threshold of 21
    When the verified tip advances from 124 to 125 with no new deposits
    Then the invoice becomes Paid
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Threshold and state boundary table; checked totals | AC-01–03 |
| Application | Refresh previous observations and stale/failure guards | AC-03–04 |
| End-to-end | Regtest generate 1 then 20 confirmations with real RPC | AC-01, AC-04 |

## 10. Implementation Tasks

- [ ] Review the domain rules and resolve blocking questions.
- [ ] Write failing tests with synthetic observations and deterministic chain state.
- [ ] Implement the minimum behavior.
- [ ] Refactor; run tests, formatting and lint.
- [ ] Verify applicable real wallet and storage contracts before release.

## 11. Security & Privacy

Do not rely solely on wallet-reported confirmation numbers, a height or a final flag without validating the adapter contract. Never equate Paid with risk-free irreversible settlement.

## 12. Dependencies

US-008, US-013, US-012; US-004 owns immutable invoice creation. EP-04 provides consistent canonical evidence. Proposed ADR-0008.

## 13. Open Questions

Approve production threshold(s), snapshot freshness criteria and whether to persist a policy version on Invoice. Validate protocol reorg/finality semantics against supported networks before production.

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
