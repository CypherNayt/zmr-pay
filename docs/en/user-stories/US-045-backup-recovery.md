---
id: US-045
epic: EP-10
title: Back Up and Recover an Instance
status: proposed
priority: MVP
milestone: v0.4.0
language: en
source_version: 1
---

# US-045 — Back Up and Recover an Instance

## 1. User Story

**As a** merchant,  
**I want** a tested backup and recovery procedure,  
**So that** a failed machine does not silently erase obligations or cause duplicate settlement.

## 2. Context

A database backup alone cannot restore wallet allocation state, merchant expectations or external webhook effects. Blockchain scanning recovers chain evidence, not lost invoice terms or merchant identity.

## 3. Scope

Document consistent backup/recovery of database state, wallet watch-only state and address book, network/configuration, release/schema version, secret generations and recovery manifest. Use an application maintenance barrier or versioned consistent snapshot protocol validated across wallet and database; coordinate in-flight allocation/observation/delivery. Take regular encrypted, authenticated backups with integrity checks, restricted off-host storage, retention policy and separately controlled encryption key. Node chain cache may be restored or rebuilt via validated resync; it is not the source of invoice terms. Define proposed measurable RPO/RTO (initial drill target: <=24h backup age and <=4h restore time on documented test workload, not zero loss or production SLA). Higher durability/PITR policy and lost-key/backup-gap procedures require review before real funds.

Restore into isolated network/instance, with outgoing delivery, invoice creation and settlement readiness disabled; prevent two active writers/dispatchers from same state. Verify manifest, versions, wallet identity and scope, cursor anchor/canonical evidence, immutable address mapping and unknown reservations against wallet address book; never reassign orphan or unknown addresses. Reconcile gap with retained DB logs/validated backups and merchant records; missing terms or mappings quarantine and require operator review rather than guessed reconstruction. Re-evaluate current revocation/tombstones, rotate exposed or uncertain credentials; reconcile already delivered events and downstream order effects before enabling retries; never blindly replay acknowledged events or claim exactly-once. Re-scan/refresh evidence and corrections per EP-03/04. Permit reactivation only after explicit recovery checklist and authorization; unresolved cases remain quarantined or affected operations disabled. Measure actual data loss window and time; exercise restore on separate host with synthetic payments, corrupt or missing backup cases.

## 4. Out of Scope

Merchant spending-wallet backup, guaranteed zero loss, automatic recovery of unknowable invoice data, transparent automatic failover.

## 5. Business Rules

- BR-01: Backups are authenticated/encrypted and versioned, with tested key access.
- BR-02: Restored instance cannot accept writes or dispatch before isolation and reconciliation gates.
- BR-03: Lost invoice terms or address mappings must not be inferred from chain evidence.
- BR-04: Old backup cannot silently resurrect revoked access or replay old acknowledged deliveries.
- BR-05: Recovery objectives must be measured and failures documented; no production readiness claim from a successful Regtest restore alone.

## 6. Domain Model

BackupManifest, RecoveryPoint, RecoveryMode, ReconciliationFinding, QuarantinedAllocation, RecoveryApproval and RestoreDrillReport.

### Invariants

- INV-01: No two active instances share restored logical identity without a reviewed fencing mechanism.
- INV-02: A previously issued receiver is never silently reassigned.
- INV-03: No automatic settlement or webhook dispatch on unvalidated restored state.

## 7. Acceptance Criteria

- [ ] AC-01: A scheduled backup has consistent manifest, integrity protection, readable recovery instructions and separate key access.
- [ ] AC-02: A clean isolated restore preserves committed terms, mappings, evidence and queued intent from its recovery point; actual RPO/RTO measured.
- [ ] AC-03: Older or mismatched wallet/database snapshots trigger reconciliation and quarantine of unknown allocations, cursor mismatches and missing terms.
- [ ] AC-04: Revoked credentials and previously delivered events are reconciled before activation; no blind replay or simultaneous active instance.
- [ ] AC-05: Corruption, missing key or incomplete recovery refuses activation with actionable sanitized diagnostics.

## 8. BDD Scenarios

```gherkin
Feature: Backup and controlled restore
  Scenario: Back up a coordinated recovery point (AC-01)
    Given an isolated test instance with a committed invoice
    When controlled backup completes
    Then the manifest identifies consistent protected state and versions
  Scenario: Restore drill (AC-02)
    Given a valid backup and separate test host
    When the operator restores into recovery mode
    Then the committed invoice and receiver mapping match the recovery point
    And actual restore time and data window are recorded
  Scenario: Backup gap (AC-03)
    Given a wallet contains an address issued after the database backup
    When reconciliation runs
    Then the unknown address is quarantined and never reassigned
    And missing invoice terms are not guessed
  Scenario: Old delivery and credential history (AC-04)
    Given an old backup predates a revocation and an acknowledged delivery
    When activation is attempted
    Then access and external effects must be reconciled first
    And a second active instance is prevented
  Scenario Outline: Invalid restore (AC-05)
    Given a backup has <problem>
    When recovery attempts validation
    Then activation is blocked with a sanitized operator error
    Examples:
      | problem |
      | corrupted archive |
      | missing decryption key |
      | incomplete required state |
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Integration | Snapshot consistency, encryption and manifest | AC-01 |
| E2E | Isolated recovery and measured objectives | AC-02 |
| Failure injection | Old/mismatched snapshots and missing records | AC-03 |
| Security/recovery | Revocation, external effects, invalid archive | AC-04–05 |

## 10. Implementation Tasks

- [ ] Define consistency barrier and manifest including wallet/address-book compatibility.
- [ ] Implement automated protected backups and integrity verification with selected database tooling.
- [ ] Write recovery mode and reconciliation checklist including unrecoverable gaps.
- [ ] Exercise routine restore and old backup scenarios; record RPO/RTO and limitations.

## 11. Security & Privacy

Backups include viewing and business data; restrict access, authenticated encryption and key separation, no production data in test drills. Never copy merchant spending keys into gateway backups.

## 12. Dependencies

US-041–044; EP-02–06; validated database and wallet backup mechanisms. Recovery tests require realistic Regtest fault injection.

## 13. Open Questions

Approve backup retention, RPO/RTO and PITR requirements, wallet-consistent snapshot mechanism, credential recovery and activation authority. Verify actual wallet backup capabilities before prescribing commands.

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
