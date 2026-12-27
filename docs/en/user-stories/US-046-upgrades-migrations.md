---
id: US-046
epic: EP-10
title: Upgrade Safely and Migrate State
status: proposed
priority: MVP
milestone: v0.4.0
language: en
source_version: 1
---

# US-046 — Upgrade Safely and Migrate State

## 1. User Story

**As a** operator,  
**I want** a controlled upgrade and migration workflow,  
**So that** I can update the gateway without corrupting accounting or losing its security guarantees.

## 2. Context

Database/schema, wallet API contract and gateway release evolve independently. An older binary cannot safely run against an arbitrary newer schema.

## 3. Scope

Define release manifest (gateway build, schema, wallet/node compatibility, network, supported upgrade paths, image/artifact digest, migration versions). Ship reproducible build instructions, checksum/signature verification, dependency review and proposed SBOM. Preflight schema/network/dependency compatibility, storage headroom and tested backup availability; enter maintenance, stop new writes, drain/fence observer and dispatcher, take coordinated backup per US-045. Run versioned migrations under exclusive migration authority with transactions where supported; document non-transactional steps and interruption recovery. Preserve exact amounts, immutable mappings, idempotency, events and checkpoints; use expand/contract where needed. Refuse incompatible schema and prevent concurrent migration. Run post-upgrade validation and observation refresh before reopening. Never run old binary on incompatible schema or blindly downgrade destructive migrations; rollback binary only when explicitly compatible with committed schema/state and no new writes lost. Otherwise use reviewed forward fix or isolated restore/reconciliation (US-045), including external effects and new writes. Define supported upgrade matrix, release notes, incident runbook and Regtest upgrade drills.

## 4. Out of Scope

Rolling multi-region deployment, automatic arbitrary downgrade, unattended breaking upgrades, production SLA.

## 5. Business Rules

- BR-01: Verify artifacts and compatibility before changing state.
- BR-02: Migration lock prevents two migrators or incompatible application writes.
- BR-03: Preserve identities, exact amounts, history, revocations and queued work.
- BR-04: Fail closed after interrupted/incompatible migration; reopen only after validation.
- BR-05: Rollback cannot silently discard newer committed state or replay external effects.

## 6. Domain Model

ReleaseManifest, SchemaVersion, MigrationRecord, MigrationLock, MaintenanceBarrier, UpgradePlan and CompatibilityMatrix.

### Invariants

- INV-01: A financial identity must survive every supported migration.
- INV-02: An incompatible binary does not become ready.
- INV-03: A restore-based rollback follows the same recovery gate as disaster recovery.

## 7. Acceptance Criteria

- [ ] AC-01: Supported upgrade from previous fixture release succeeds with verified artifact, valid backup and compatibility checks.
- [ ] AC-02: Concurrent migration or incompatible network/schema/dependency blocks affected writes.
- [ ] AC-03: After migration, invoice/deposit amounts and identities, cursor, key revocations and delivery intent remain equivalent.
- [ ] AC-04: Interrupted migration enters documented recoverable or maintenance mode without false readiness.
- [ ] AC-05: Rollback strategy is tested for compatible binary rollback and rejected incompatible rollback; restore path follows US-045.

## 8. BDD Scenarios

```gherkin
Feature: Controlled upgrade
  Scenario: Supported upgrade (AC-01)
    Given a verified supported release and coordinated backup
    When the documented upgrade runs
    Then preflight and post-upgrade checks pass
  Scenario: Incompatible schema (AC-02)
    Given a binary cannot read the installed schema version
    When it starts during an upgrade
    Then it refuses state-changing operations
  Scenario: Preserve payment history (AC-03)
    Given fixtures contain committed deposits, revoked keys and pending deliveries
    When migration completes
    Then exact accounting and logical identities are preserved
  Scenario: Interrupted migration (AC-04)
    Given a migration in progress
    When its process is killed
    Then service remains unavailable for affected operations until validated recovery
  Scenario: Unsafe downgrade (AC-05)
    Given new committed writes and an incompatible previous binary
    When rollback is requested
    Then direct downgrade is refused
    And restore-based recovery requires isolation and reconciliation
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Contract | Release manifest and compatibility matrix | AC-01–02 |
| DB integration | Migration constraints, invariants, concurrent lock | AC-02–03 |
| Failure injection | Interrupted and non-transactional migration | AC-04 |
| E2E | Upgrade and reviewed rollback paths | AC-01,03,05 |

## 10. Implementation Tasks

- [ ] Define release/compatibility and migration policy ADR.
- [ ] Build fixture datasets representing each supported old schema.
- [ ] Implement migration lock, schema check, preflight and post-upgrade invariants.
- [ ] Test interrupted upgrades, compatible rollback and blocked incompatible rollback; publish runbook.

## 11. Security & Privacy

Verify release integrity and dependency provenance. Keep migration privilege separate from runtime write access; no credentials in release bundles. Backups and recovery remain protected.

## 12. Dependencies

US-041–045; EP-02–06; compatible node/wallet RPC versions.

## 13. Open Questions

Approve release signing mechanism, supported upgrade window, database migration tool and non-transactional migration policy.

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
- [US-045](../user-stories/US-045-backup-recovery.md)
