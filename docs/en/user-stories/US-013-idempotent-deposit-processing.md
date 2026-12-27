---
id: US-013
epic: EP-03
title: Prevent Duplicate Payment Accounting
status: proposed
priority: MVP
milestone: v0.2.0
language: en
source_version: 1
---

# US-013 — Prevent Duplicate Payment Accounting

## 1. User Story

**As a** merchant,  
**I want** to process repeated observations without duplicating deposits or notifications,  
**So that** invoice totals and downstream events remain accurate after retries and restarts.

## 2. Context

The same Regtest deposit appeared on repeated list_deposits calls. The RPC returned an output-level ID and an opaque next_cursor. A crash can occur between observation, persistence and delivery.

## 3. Scope

Define deposit identity uniqueness, replay semantics, atomic checkpoint/state/event persistence, concurrent ingestion and recovery.

## 4. Out of Scope

Choosing database technology (EP-10), actual polling protocol (EP-04), webhook transport and retry implementation (EP-06).

## 5. Business Rules

- BR-01: Use validated DepositId (network, transaction ID, pool, output index) as the accounting identity; distinct merchant wallet observations cannot create independent credits for the same canonical output.
- BR-02: An identical observation is a no-op for amount totals and domain transitions. Confirmation or canonical location changes update the existing record after validation; conflicting amount or receiver is quarantined and requires reconciliation.
- BR-03: Persist deposit updates, derived invoice revision, event record and matching resume checkpoint in one durable transaction, or an equivalent recoverable protocol validated under crashes.
- BR-04: Advance only a checkpoint whose pages and coverage were processed successfully; treat cursor as opaque and tied to network, wallet and query semantics. A new-deposits cursor never substitutes for confirmation refresh.
- BR-05: Serialize or use concurrency controls for overlapping commits. Give state-change events stable IDs linked to committed transitions. Replayed ingestion must not create another logical event; later delivery may be at least once.

## 6. Domain Model

DepositRepository with unique identity, InvoiceRepository with revision/concurrency control, ObservationCheckpoint, and Outbox or equivalent durable event journal. The storage adapter implements atomic commit.

### Invariants

- INV-01: One canonical DepositId contributes its value at most once.
- INV-02: No committed checkpoint skips uncommitted observations.
- INV-03: One committed state transition creates one logical event identity.

## 7. Acceptance Criteria

- [ ] AC-01: Processing an identical canonical output twice leaves totals and logical event count unchanged.
- [ ] AC-02: Two distinct outputs in one transaction count separately; conflicting observations with the same ID cannot silently change amount or receiver.
- [ ] AC-03: Concurrent ingestion and restart after a crash preserve unique totals and checkpoint consistency.
- [ ] AC-04: A failed commit or incomplete page does not advance the checkpoint; replay after a lost response returns the committed state without duplicate effects.

## 8. BDD Scenarios

```gherkin
Feature: Prevent Duplicate Payment Accounting

  Scenario: Repeated observation (AC-01)
    Given an invoice with one recorded 5 ZMR canonical deposit
    When the same observation is processed again
    Then the received total remains 5 ZMR
    And no duplicate transition event is recorded

  Scenario: Distinct outputs (AC-02)
    Given two different output indexes in the same transaction
    When both canonical observations are processed
    Then both outputs contribute exactly once

  Scenario: Conflicting identity (AC-02)
    Given a recorded deposit identity and amount
    When the same identity is reported with a different amount
    Then the observation is quarantined
    And the recorded amount is not silently replaced

  Scenario: Concurrent replay (AC-03)
    Given two workers observe the same new canonical output
    When both attempt to commit it
    Then only one accounting record exists
    And at most one logical event is committed for the transition

  Scenario: Failed transaction (AC-03, AC-04)
    Given a committed resume checkpoint
    When a page fails before atomic commit
    Then the checkpoint remains unchanged
    When processing is retried successfully after restart
    Then its deposits are accounted for exactly once

  Scenario: Lost response (AC-04)
    Given a page was committed but its processing response was lost
    When the same page is replayed
    Then totals and logical event identities remain unchanged
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Identity equality, conflicts, deterministic transitions | AC-01–02 |
| Application | Replay, pagination and injected crash boundaries | AC-01–04 |
| Integration | Unique constraints, concurrent storage and durable checkpoint/event commit | AC-03–04 |

## 10. Implementation Tasks

- [ ] Review the domain rules and resolve blocking questions.
- [ ] Write failing tests with synthetic observations and deterministic chain state.
- [ ] Implement the minimum behavior.
- [ ] Refactor; run tests, formatting and lint.
- [ ] Verify applicable real wallet and storage contracts before release.

## 11. Security & Privacy

Protect against replay, inconsistent identities and concurrent double-credit. Never use txid, label or cursor alone as the deposit identity.

## 12. Dependencies

US-003, US-008, US-009, US-012. EP-04 defines cursor semantics; EP-10 validates durable storage; EP-06 uses the event journal. Proposed ADR-0012.

## 13. Open Questions

Choose transaction boundaries and storage adapter. Verify complete-page cursor advancement, cursor scope and invalidation on the actual wallet. Define event revision semantics; no exactly-once network delivery assumption.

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
