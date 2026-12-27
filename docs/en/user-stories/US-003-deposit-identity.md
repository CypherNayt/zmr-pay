---
id: US-003
epic: EP-01
title: Deposit Identity
status: proposed
priority: MVP
milestone: v0.1.0
language: en
source_version: 1
---

# US-003 — Deposit Identity

## 1. User Story

**As a** merchant,  
**I want** to distinguish each observed incoming output,  
**So that** payments can be accounted for without confusing distinct deposits.

## 2. Context

Regtest RPC returned a txid:pool:index identifier for a Sapling deposit.

## 3. Scope

Construct and compare identities from validated transaction ID, pool, output index and network context.

## 4. Out of Scope

Persistence deduplication, cursor handling, reorg reconciliation and settlement.

## 5. Business Rules

- BR-01: Different outputs or pools must not collide; identical identity compares equal; isolate networks.

## 6. Domain Model

DepositId, ShieldedPool, Network; proposed structured identity.

### Invariants

- INV-01: Identity is independent of confirmations, block height and amount.

## 7. Acceptance Criteria

- [ ] AC-01: Repeated observations of the same identity compare equal.
- [ ] AC-02: Different output indices, pools or networks compare unequal.
- [ ] AC-03: Reject malformed transaction IDs and unsupported pools or invalid indices.

## 8. BDD Scenarios

```gherkin
Feature: Deposit Identity

  Scenario: Repeated observation (AC-01)
    Given two observations of the same network, transaction, pool and output index
    When their identities are compared
    Then they are equal

  Scenario Outline: Distinct output (AC-02)
    Given two otherwise identical deposit identities
    When their <component> differs
    Then they are unequal
    Examples:
      | component |
      | output index |
      | pool |
      | network |

  Scenario: Invalid identity (AC-03)
    Given a malformed transaction identifier
    When a deposit identity is constructed
    Then an invalid identity error is returned
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Domain behavior and boundary failures | AC-01–03 |
| Integration | Protocol fixtures and adapter contract where applicable | AC-01–03 |

## 10. Implementation Tasks

- [ ] Resolve blocking questions.
- [ ] Write failing tests.
- [ ] Implement minimum behavior.
- [ ] Refactor and run checks.

## 11. Security & Privacy

Treat external inputs as untrusted. Return explicit errors; do not log secrets or real customer addresses.

## 12. Dependencies

ADR-0012 proposed reference; wallet RPC contract.

## 13. Open Questions

Verify Orchard output indexing and RPC identity stability across reorgs; confirm index bounds and supported pools.

## 14. Definition of Done

- [ ] All acceptance criteria and failure tests pass.
- [ ] Formatting, lint and tests pass.
- [ ] Relevant ADRs and documentation updated.
- [ ] Reviewed and merged.

## 15. References

- [Epic](../epics/EP-01-domain-foundations.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
