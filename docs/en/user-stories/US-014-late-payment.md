---
id: US-014
epic: EP-03
title: Handle Late Payments
status: proposed
priority: MVP
milestone: v0.2.0
language: en
source_version: 1
---

# US-014 — Handle Late Payments

## 1. User Story

**As a** merchant,  
**I want** to identify funds arriving after an invoice deadline,  
**So that** I can reconcile received funds and decide whether fulfillment is appropriate.

## 2. Context

An expired invoice still has a valid receiving address. The EP-02 model separates expiration from settlement, and detection can be delayed by offline or catching-up wallets.

## 3. Scope

Classify canonical deposits against the immutable expiry deadline, keep complete financial accounting and expose an explicit late/unknown timing condition for merchant review.

## 4. Out of Scope

Automatic refund, automatic acceptance of late orders, changing invoice terms, legal determination of actual payment time and checkout UX.

## 5. Business Rules

- BR-01: Continue observing expired addresses; never reuse an allocation. Expiration does not discard or invalidate funds.
- BR-02: Proposed deterministic MVP policy uses the canonical inclusion block timestamp as a business proxy for arrival: timestamp < expires_at is OnTime; timestamp >= expires_at is Late. This is not a trusted wall-clock proof and depends on validated timestamp access and consensus rules.
- BR-03: If canonical timestamp or evidence is unavailable, classify timing as Unknown; do not infer lateness from scan time, tip time or receipt notification time.
- BR-04: Count all validated canonical deposits in financial settlement, including late deposits, and expose timing flags separately. An invoice may be Expired and Paid together; the merchant decides fulfillment. Late or unknown timing requires review and must not silently authorize normal fulfillment.
- BR-05: Track timing per deposit, aggregate late and unknown received/confirmed amounts, and recompute after reorg if inclusion changes. Repeated observations alone cannot change timing.

## 6. Domain Model

DepositTiming (OnTime, Late, Unknown) is an observation-derived value; ExpirationStatus and SettlementStatus are independent. SettlementSummary contains late/unknown totals and review indicators. Clock determines expiration; inclusion evidence determines proposed timing.

### Invariants

- INV-01: Expiry cannot erase a canonical deposit.
- INV-02: Late or unknown timing cannot disappear merely because a deposit becomes confirmed.
- INV-03: A financial Paid state does not imply authorization to fulfill an expired or timing-ambiguous order.

## 7. Acceptance Criteria

- [ ] AC-01: A deposit included before expiry but discovered after expiry is OnTime under the proposed policy.
- [ ] AC-02: A deposit included exactly at or after expiry is Late and recorded; if confirmed funds suffice, financial settlement is Paid with an explicit late-payment review flag.
- [ ] AC-03: Missing canonical timestamp yields Unknown timing and review, while valid canonical funds remain accounted for.
- [ ] AC-04: A verified reorg changing the inclusion time reevaluates timing and totals without duplicate credit.

## 8. BDD Scenarios

```gherkin
Feature: Handle Late Payments

  Scenario: Detection delayed (AC-01)
    Given an invoice expires at 2030-01-01T11:00:00Z
    And the canonical inclusion block timestamp is 2030-01-01T10:59:59Z
    When the wallet detects the deposit at 2030-01-01T11:15:00Z
    Then its timing is OnTime

  Scenario Outline: Deadline boundary (AC-02)
    Given an invoice for 5 ZMR expires at 2030-01-01T11:00:00Z
    When its fully confirmed canonical 5 ZMR deposit has inclusion time <time>
    Then its timing is Late
    And financial settlement is Paid
    And merchant review is required
    Examples:
      | time                 |
      | 2030-01-01T11:00:00Z |
      | 2030-01-01T11:00:01Z |

  Scenario: Missing inclusion time (AC-03)
    Given a valid canonical deposit without a verified timestamp
    When timing is classified
    Then its timing is Unknown
    And its value remains in financial accounting
    And merchant review is required

  Scenario: Re-inclusion after deadline (AC-04)
    Given an OnTime canonical deposit before expiry
    When a verified reorganization reincludes it in a block timestamped after expiry
    Then its timing becomes Late
    And its value is counted once
    And merchant review is required
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Time comparison, Unknown and independent flags | AC-01–03 |
| Application | Delayed discovery, expired address monitoring and reorg timing | AC-01–04 |
| Integration | Verify actual canonical timestamp retrieval and semantics | AC-01–04 |

## 10. Implementation Tasks

- [ ] Review the domain rules and resolve blocking questions.
- [ ] Write failing tests with synthetic observations and deterministic chain state.
- [ ] Implement the minimum behavior.
- [ ] Refactor; run tests, formatting and lint.
- [ ] Verify applicable real wallet and storage contracts before release.

## 11. Security & Privacy

Block timestamps may differ from actual payment time. Do not present this policy as authoritative timing proof; a review flag must be exposed to downstream integrators.

## 12. Dependencies

US-007, US-008, US-009, US-012, US-013. EP-04 must supply validated canonical time evidence. EP-06/EP-08 must convey review separately from settlement.

## 13. Open Questions

Review whether canonical block time is acceptable for the MVP given miner influence and clock skew. If unavailable or unsuitable, remain Unknown pending an alternative policy ADR. Define fulfillment and notification semantics with merchants before release.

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
