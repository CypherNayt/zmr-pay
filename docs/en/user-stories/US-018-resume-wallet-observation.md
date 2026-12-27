---
id: US-018
epic: EP-04
title: Resume Wallet Observation After Interruption
status: proposed
priority: MVP
milestone: v0.2.0
language: en
source_version: 1
---

# US-018 — Resume Wallet Observation After Interruption

## 1. User Story

**As an** operator,  
**I want** to resume deposit observation after a restart or failure,  
**So that** no invoice is missed or credited twice when the gateway or wallet stops.

## 2. Context

The local list_deposits response included next_cursor (v1:105:<block_hash>), more=false and scanned_height 125. At minconf 1, the cursor horizon was 105 at tip 105; at minconf 21 it was 85 before full confirmation. Cursor semantics are wallet-specific and opaque.

## 3. Scope

Define restart recovery, scoped checkpoints, complete-page polling, idempotent application of records, confirmation refresh and explicit reorg/rescan paths. Include wallet restarts, credential rotation and disruptive storage failures.

## 4. Out of Scope

Choosing database or managed services (EP-10), inventing cursor syntax, webhook HTTP delivery (EP-06), automatic spending or changing consensus rules.

## 5. Business Rules

- BR-01: Persist opaque cursor and scope including wallet identity, network, method/filter semantics, validated coverage and associated chain anchor. Do not parse or manufacture cursors; changing minconf or other incompatible query semantics requires a separate cursor scope or verified recovery.
- BR-02: Propose a canonical discovery stream at minconf=1, with independent confirmation reevaluation of existing records. Validate the real contract before relying on this plan; never advance the minconf=21 stream using a minconf=1 cursor.
- BR-03: Process pages until complete according to validated more/next_cursor semantics. Detect repeated/non-progressing cursors, missing pages and inconsistent anchor metadata; stop and report rather than silently skipping coverage.
- BR-04: Commit page observations, invoice state revisions, durable domain events and matching checkpoint in the same recoverable storage unit (US-013). If a response is lost, replay from the last committed checkpoint.
- BR-05: When the wallet or node is unavailable, catch-up is incomplete or a persisted anchor diverges, resume only from verified coverage, using reconciliation or a safe rescan per US-012. Never classify missing outputs as orphaned solely from an incomplete page.
- BR-06: On successful restart, revalidate binding and refresh confirmation depths, even without new deposits. Rotate/reload credentials without resetting scope if identity is unchanged; changing wallet binding requires explicit recovery.

## 6. Domain Model

ObserverWorker, ObservationCheckpointStore, PaymentObserver, ReconciliationService and durable event journal. Checkpoints own scoped cursor bytes and evidence; the core does not know RPC syntax. A single worker per scope or equivalent concurrency control avoids conflicting advancement.

### Invariants

- INV-01: Committed cursor never skips uncommitted observations.
- INV-02: Replay does not duplicate financial effects or logical events.
- INV-03: No current Paid decision is made from unavailable recovery evidence.

## 7. Acceptance Criteria

- [ ] AC-01: After clean restart, reading resumes from the committed scoped cursor, previously processed deposits remain unique, and later deposits are detected.
- [ ] AC-02: Crash before commit keeps the previous checkpoint; crash after commit but before acknowledgement is replay-safe.
- [ ] AC-03: Multiple pages are processed with verified progression; repeated cursor or malformed/incomplete page stops advancement.
- [ ] AC-04: A cursor from an incompatible minconf/filter/network/wallet scope or invalidated canonical anchor is rejected and triggers verified recovery.
- [ ] AC-05: Previously observed deposits gain confirmations after restart even when the new output list is empty; interrupted nodes or wallets expose non-current availability.

## 8. BDD Scenarios

```gherkin
Feature: Resume Wallet Observation After Interruption

  Scenario: Resume committed progress (AC-01)
    Given a durable checkpoint and one accounted deposit
    When the observer restarts and reads from that checkpoint
    Then the previous deposit remains counted once
    And later canonical deposits are accounted for

  Scenario Outline: Recover from a crash (AC-02)
    Given an observed page and its checkpoint
    When the worker crashes <boundary>
    And restarts and replays as needed
    Then the canonical deposits are accounted for exactly once
    And the checkpoint only represents committed coverage
    Examples:
      | boundary |
      | before atomic commit |
      | after commit but before acknowledgement |

  Scenario: Non-progressing page (AC-03)
    Given a page reports more results
    When the next cursor repeats without progressing
    Then the worker stops the batch
    And no checkpoint is advanced beyond verified committed coverage

  Scenario Outline: Incompatible checkpoint (AC-04)
    Given a persisted observation checkpoint
    When the resumed context differs by <scope>
    Then the checkpoint is not reused silently
    And recovery is required
    Examples:
      | scope |
      | network |
      | wallet identity |
      | confirmation filter |
      | invalid canonical anchor |

  Scenario: Restart with no new outputs (AC-05)
    Given a stored deposit at 20 confirmations and a threshold of 21
    When the worker restarts at a verified tip with 21 confirmations
    And the discovery stream returns no new outputs
    Then its existing deposit is reevaluated
    And sufficient confirmed total enables Paid

  Scenario: Wallet temporarily unavailable (AC-05)
    Given a committed checkpoint
    When the wallet is stopped
    Then observation is non-current
    And the checkpoint is preserved
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Cursor scope and progress policy | AC-03–04 |
| Application | Crash boundaries, replay, availability and confirmation refresh | AC-01–05 |
| Integration | Durable repository, actual wallet pagination/restart and representative reorg recovery | AC-01–05 |

## 10. Implementation Tasks

- [ ] Review the domain rules and resolve blocking questions.
- [ ] Write failing tests with synthetic observations and deterministic chain state.
- [ ] Implement the minimum behavior.
- [ ] Refactor; run tests, formatting and lint.
- [ ] Verify applicable real wallet and storage contracts before release.

## 11. Security & Privacy

Treat cursors as scoped sensitive metadata. Never log raw credentials or full private observation data. Fail closed if recovery is ambiguous; preserve historical state and corrective audit trail.

## 12. Dependencies

US-013, US-012, US-009, US-015, US-016, US-017. EP-10 validates durable checkpoint storage. Proposed ADR-0012 and ADR-0009.

## 13. Open Questions

Verify exact list_deposits cursor parameter, inclusivity, paging/truncation semantics, how catching_up/final are defined, and cursor invalidation behavior in the supported wallet. Establish safe birthday/rescan procedure preserving address reservations. Validate real restart, page-boundary and reorg cases before production.

## 14. Definition of Done

- [ ] Acceptance criteria and applicable failure tests pass.
- [ ] Regtest integration evidence is recorded where required; production Orchard and recovery gaps are tracked.
- [ ] Formatting, lint and tests pass.
- [ ] Relevant ADRs, glossary and diagrams are reconciled.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-04](../epics/EP-04-wallet-integration.md)
- [EP-03](../epics/EP-03-payment-detection-settlement.md)
- [EP-02](../epics/EP-02-invoice-management.md)
- [Domain glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
