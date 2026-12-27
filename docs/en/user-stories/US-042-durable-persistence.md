---
id: US-042
epic: EP-10
title: Persist Payment State Durably
status: proposed
priority: MVP
milestone: v0.4.0
language: en
source_version: 1
---

# US-042 — Persist Payment State Durably

## 1. User Story

**As a** merchant,  
**I want** durable and transactionally consistent payment records,  
**So that** a restart or crash does not silently lose a payment or credit it twice.

## 2. Context

The invoice, observation and webhook epics require persistent idempotency, exact amounts and atomic deposit/checkpoint processing. PostgreSQL is a proposed initial database, not an accepted technology ADR.

## 3. Scope

Define a storage port and a transactional implementation with database-enforced invariants. Persist merchant scope and API key verifiers, invoice terms and immutable receiver allocation, allocation reservation (including uncertain outcomes), idempotency key and request fingerprint, unique deposit identity (network, txid, pool, output index), evidence and revisions, opaque wallet/query-scoped checkpoint, event/outbox and delivery attempt state, subscription generation and audit/reconciliation markers. Use exact integer atomic units or bounded exact decimal storage after amount-range ADR, never floating point. 
Commit deposit changes, invoice revision, event/outbox and checkpoint in one transaction at the documented page/processing boundary. Refresh existing confirmations and canonical evidence independently of cursor advancement. Apply unique constraints and appropriate locks/version checks under concurrent workers; default single active observer/instance with durable fencing if multiple worker processes are supported. Reserve address allocation before external wallet call; on unknown response reconcile address book and mark unresolved, never repeat allocation blindly. Use durable commits, documented database durability config, safe connection pool/timeouts, disk bounds and explicit unavailable state when storage fails. Crash injection at every transaction and external-call boundary; retries converge on committed identity, not assumed exactly-once effects.

## 4. Out of Scope

Choosing the final database without ADR, cross-region replication, distributed consensus, reconstructing merchant terms from blockchain, exactly-once HTTP delivery.

## 5. Business Rules

- BR-01: No acknowledgment before durable commit.
- BR-02: Identity uniqueness and merchant/network scope are enforced by schema and application.
- BR-03: No cursor advancement without associated evidence and outbox transaction.
- BR-04: Persist unresolved wallet allocation rather than recycling an address.
- BR-05: Storage failure blocks affected writes and truthful current settlement; historical status remains explicitly historical.

## 6. Domain Model

StoragePort, UnitOfWork, InvoiceRevision, AllocationReservation, DepositId, ObservationCheckpoint, OutboxEvent, DeliveryLease, RecoveryMarker.

### Invariants

- INV-01: A network-scoped deposit is credited at most once to its immutable mapping.
- INV-02: A committed revision and required outbox event cannot be separated from checkpoint advancement.
- INV-03: Identifiers and amounts survive process termination without lossy conversion.

## 7. Acceptance Criteria

- [ ] AC-01: Schema tests enforce exact amount bounds, owned mappings and uniqueness under concurrency.
- [ ] AC-02: Crash before/after commit leaves either the entire logical transaction or none; retry deduplicates.
- [ ] AC-03: Uncertain address allocation survives restart and is reconciled without issuing another address automatically.
- [ ] AC-04: Observer resumes scoped cursor, refreshes confirmations and handles stale or reorg evidence using EP-03/04 rules.
- [ ] AC-05: Storage unavailability, exhausted disk or lock contention produce bounded retry/backpressure and no false Paid or premature success.

## 8. BDD Scenarios

```gherkin
Feature: Durable payment state
  Scenario: Concurrent deposit replay (AC-01)
    Given two workers process the same scoped deposit identity
    When both attempt a credit
    Then one logical deposit exists and the exact sum is unchanged
  Scenario Outline: Crash at commit boundary (AC-02)
    Given a deposit with an invoice revision and an outbox event
    When the process is killed <boundary>
    Then retry converges to one committed revision and matching event/checkpoint
    Examples:
      | boundary |
      | before commit |
      | after commit before response |
  Scenario: Wallet allocation timeout (AC-03)
    Given a durable reservation and an unknown wallet response
    When the gateway restarts
    Then the reservation is unresolved until reconciled
    And no new address is allocated blindly
  Scenario: Scoped restart (AC-04)
    Given a committed cursor and a deposit with changed canonical evidence
    When observation resumes
    Then the correct scope resumes and existing evidence is refreshed
  Scenario: Disk unavailable (AC-05)
    Given durable storage cannot commit
    When a payment update is attempted
    Then no new current Paid or success is acknowledged
    And an operator-visible degraded state appears
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Exact amounts and state transitions | AC-01 |
| Database integration | Constraints, concurrent transactions, crash boundaries | AC-01–03 |
| Regtest E2E | Cursor, reorg and retry recovery | AC-02–04 |
| Failure injection | Disk, lock and connection loss | AC-05 |

## 10. Implementation Tasks

- [ ] Draft database selection ADR and schema invariants; compare PostgreSQL and SQLite against concurrency and recovery needs.
- [ ] Introduce repository and transactional storage ports; implement migrations once chosen.
- [ ] Implement transaction, uniqueness, reservation and outbox tests before adapter integration.
- [ ] Add process-kill tests and bounded storage failure behavior.

## 11. Security & Privacy

Encrypt protected storage/backups as appropriate; least privilege DB roles, separate migration role, parameterized queries, no secrets or raw sensitive request bodies in logs. Persist credential verifiers, not raw merchant keys.

## 12. Dependencies

US-013, US-018, EP-02–06; US-045/046. Storage work starts earlier than v0.4.0.

## 13. Open Questions

Database ADR, monetary range, transaction isolation and fencing strategy, retention of accounting/idempotency/revocation records, backup strategy.

## 14. Definition of Done

- [ ] All acceptance criteria and applicable failure scenarios pass.
- [ ] Relevant unit, application, integration and recovery tests pass.
- [ ] Formatting, lint and CI pass.
- [ ] Security and privacy review is complete; deferred work is tracked.
- [ ] Deployment contracts, ADRs and relevant diagrams are aligned.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-10](../epics/EP-10-deployment-operations.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)
- [PostgreSQL backup and restore](https://www.postgresql.org/docs/current/backup.html)
