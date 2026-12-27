---
id: EP-10
title: Deployment & Operations
status: proposed
priority: MVP
milestone: v0.4.0
language: en
source_version: 1
---

# EP-10 — Deployment & Operations

## 1. Context

ZMR Pay is a non-custodial Rust payment gateway. The Regtest proof verified a local watch-only wallet deposit through RPC, not production Orchard readiness. Deployment must preserve payment integrity through process, dependency and host failures. This epic targets v0.4.0 self-hosted beta; no real funds in the beta. Storage, secrets and deployment foundations begin during earlier MVP epics.

## 2. Objective

Provide a reproducible self-hosted profile, durable payment state, protected credentials, operational health, tested recovery and safe upgrades without spending authority.

## 3. Business Value

Merchants can operate their own gateway with clear ownership, auditability and recoverability. Contributors have explicit operational acceptance tests instead of assuming that a working demo is production-ready.

## 4. Scope

- Host-native Linux reference installation and proposed Docker/Compose packaging with reviewed private RPC transport.
- Transactional storage and restart-safe observation/outbox.
- Credential isolation, rotation, health and observability.
- Coordinated backup, isolated restore and reconciliation.
- Versioned upgrade/migration, compatibility and rollback.

## 5. Out of Scope

Managed hosting, custody, automatic refunds, high-availability clusters, fiat conversion, production fund acceptance in beta, and guaranteed zero loss or exactly-once external delivery.

## 6. Business Rules

- Keep wallet/node RPC private; no exposed database or metrics. Container loopback is not host loopback.
- Separate Regtest and Mainnet identities, secrets, data and ports. No silent fallback.
- Merchant spending wallet remains external; only watch-only access.
- Exact atomic accounting, immutable address mappings, durable idempotency and atomic evidence/checkpoint/outbox.
- Readiness and freshness are separate from liveness. Fail closed on unknown identity or unvalidated evidence.
- A restored or upgraded instance cannot resume until required checks and reconciliation pass. No automatic replay of old acknowledgments.

## 7. Domain Concepts

DeploymentProfile, NetworkIdentity, UnitOfWork, ObservationCheckpoint, OutboxEvent, SecretReference, HealthSnapshot, BackupManifest, RecoveryMode, MigrationRecord. PostgreSQL is a proposed storage candidate pending ADR; Docker Compose is a proposed deployment option, not an already tested solution.

## 8. User Stories

| ID | Story | Priority |
|---|---|---|
| US-041 | [Deploy a Self-Hosted Instance](../user-stories/US-041-self-hosted-deployment.md) | MVP |
| US-042 | [Persist Payment State Durably](../user-stories/US-042-durable-persistence.md) | MVP |
| US-043 | [Protect Secrets and Runtime Boundaries](../user-stories/US-043-secrets-runtime-security.md) | MVP |
| US-044 | [Monitor Health and Payment Operations](../user-stories/US-044-monitoring-health.md) | MVP |
| US-045 | [Back Up and Recover an Instance](../user-stories/US-045-backup-recovery.md) | MVP |
| US-046 | [Upgrade Safely and Migrate State](../user-stories/US-046-upgrades-migrations.md) | MVP |

## 9. Dependencies

EP-01 exact amounts and identifiers; EP-02 invoices; EP-03 deposit processing and reorgs; EP-04 wallet observation; EP-05 merchant API; EP-06 event delivery. EP-07–09 consume operational contracts later. Earlier epics implement their storage/security foundations before beta integration.

## 10. Security & Privacy

Separate watch-only from spending authority. Least privilege, private RPC and database, HTTPS public API, scoped credentials, sanitized logs, protected backups, release integrity, strict network scope and recovery-mode isolation. Viewing keys and invoice metadata are sensitive. Mainnet Orchard-only functionality must be independently validated before any production funds.

## 11. Risks & Open Questions

- Actual safe container-to-wallet transport and wallet-consistent backup semantics require verification.
- Database selection, monetary bounds, migration tooling, RPO/RTO and alert thresholds require ADR/review.
- Old backups can omit invoice terms and external effects; chain data cannot reconstruct them. Reconciliation may be incomplete and must block affected operations.
- Resource sizing, versions and recovery objectives require measured drills.

## 12. Acceptance Criteria

- [ ] All six story acceptance suites pass in a supported isolated deployment.
- [ ] Regtest full payment flow survives process restarts and injected commit failures without duplicate credit.
- [ ] Public exposure, secret isolation and redaction tests pass.
- [ ] Backup/restore and migration drills record outcomes and enforce recovery gate.
- [ ] Supported versions, limitations, installation and operations runbook are published; beta expressly excludes production funds.

## 13. Definition of Done

- [ ] Storage and deployment ADRs approved; implementation, tests and CI pass.
- [ ] Host-native installation and any advertised container profile are actually tested.
- [ ] Reorg, stale observation, wallet failure, crash, lost response, backup gap and migration interruption tests pass.
- [ ] Security and operational review complete; issues tracked.
- [ ] Documentation and diagrams reviewed; roadmap updated if scope changes.
- [ ] Mainnet release remains separately gated on actual Orchard path and production readiness.

## 14. Diagrams

![Deployment and operations trust boundaries](../../assets/diagrams/architecture/deployment-operations.svg)

[Editable Excalidraw source](../../assets/diagrams/architecture/deployment-operations.excalidraw)

## 15. References

- [Vision](../VISION.md)
- [Roadmap](../ROADMAP.md)
- [Glossary](../GLOSSARY.md)
- [Docker Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)
- [PostgreSQL backup and restore](https://www.postgresql.org/docs/current/backup.html)
