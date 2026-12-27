---
id: US-043
epic: EP-10
title: Protect Secrets and Runtime Boundaries
status: proposed
priority: MVP
milestone: v0.4.0
language: en
source_version: 1
---

# US-043 — Protect Secrets and Runtime Boundaries

## 1. User Story

**As a** self-hosting operator,  
**I want** to protect runtime credentials and isolate the gateway,  
**So that** compromise of an application component does not grant spending authority.

## 2. Context

The wallet server uses a bearer token; node RPC uses a cookie that changes at restart. Merchant API keys and webhook signing secrets have different lifetimes and purposes. A viewing key is not a spending key, but reveals sensitive transaction information.

## 3. Scope

Create a secret inventory and provisioning/rotation runbook. Separate wallet RPC token, node cookie (read by authorized wallet process only), database credential, merchant API key verifier, webhook signing keys, checkout signing keys when applicable, TLS private key and backup encryption key. Restrict each to the service/user that needs it. Store watch-only wallet files and viewing key access privately; never import seed, WIF or merchant spending keys into the gateway. Use private files or reviewed secret manager, file-backed Compose secrets where supported, runtime injection, no secrets in argv, images, Git, examples, URL parameters or diagnostics. Restrict filesystem permissions, process credentials, network and egress; sign/verify release integrity and audit access. Rotate on compromise and document dependency-specific reload/restart; reconcile pending webhook attempts and revocation when key generation changes according to EP-05/06. Never assume Compose secrets encrypt host source files. Protect private observability and backup tooling under separate access.

## 4. Out of Scope

Custodial key management, universal HSM support, public wallet RPC, automated rotation for every external dependency.

## 5. Business Rules

- BR-01: Separate credentials by service, purpose, scope and environment.
- BR-02: Refuse missing/default/invalid secrets; no insecure fallback.
- BR-03: Watch-only authority only; private viewing data is protected.
- BR-04: Rotation and revocation are explicit, audited and tested without logging secret values.
- BR-05: Use least privilege for runtime, deployment and backup; no privileged container or Docker socket.

## 6. Domain Model

SecretReference, CredentialGeneration, ServicePrincipal, SecretProvider, RevocationRecord, AccessPolicy.

### Invariants

- INV-01: A gateway process must never hold signing authority over merchant funds.
- INV-02: Secret contents do not appear in logs, exported config or build artifacts.
- INV-03: A revoked credential cannot be resurrected by restart or unreviewed restore.

## 7. Acceptance Criteria

- [ ] AC-01: Service starts with correctly scoped file-based secrets and rejects missing/default credentials.
- [ ] AC-02: Permission and reachability tests show private credentials are unreadable by unauthorized services.
- [ ] AC-03: Log/error/config/CI scans using synthetic canary secrets reveal no raw credentials.
- [ ] AC-04: Rotation/revocation tests show old API credentials fail, dependency credentials recover only through authorized procedure and pending deliveries follow reviewed key-generation rules.
- [ ] AC-05: Watch-only setup and release/runtime hardening checklist passes; no seed/WIF, privileged runtime or publicly exposed RPC.

## 8. BDD Scenarios

```gherkin
Feature: Secrets and isolation
  Scenario: No insecure fallback (AC-01)
    Given a required wallet token is missing
    When the gateway starts
    Then it refuses the affected operation without exposing the token
  Scenario: Least privilege (AC-02)
    Given the gateway and wallet have distinct runtime identities
    When an unauthorized process attempts to read restricted credentials
    Then access is denied
  Scenario: Redaction (AC-03)
    Given synthetic canary credentials in a test deployment
    When failures occur and diagnostics are collected
    Then no canary value appears in logs or exported configuration
  Scenario: Rotate API credentials (AC-04)
    Given an active scoped key and queued webhook deliveries
    When authorized rotation and revocation complete
    Then the revoked key is rejected
    And delivery key generations follow the documented policy
  Scenario: Watch-only boundary (AC-05)
    Given the reference deployment is inspected
    When its accessible wallet files, mounts and privileges are reviewed
    Then no merchant spending secret or privileged runtime is required
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Config and redaction | AC-01,03 |
| Security integration | ACLs, denied access, isolation and canary scans | AC-02–03,05 |
| E2E | Rotation, revocation and delivery recovery | AC-04 |

## 10. Implementation Tasks

- [ ] Write secret inventory and threat model; provision scoped test credentials.
- [ ] Implement secret-reference loader and sanitized errors.
- [ ] Define rotation and compromised-credential runbook, including cookie refresh.
- [ ] Automate canary, permissions and config scans; review image dependencies.

## 11. Security & Privacy

Confidentiality includes wallet addresses, viewing keys, amounts, merchant identifiers and metadata. No secret examples containing real credentials. Restrict access to host secret files; use authenticated encryption for backups.

## 12. Dependencies

EP-04–06; US-041/042/045; EP-08 scoped checkout credentials when implemented.

## 13. Open Questions

Select production-profile secret provider, rotation windows, file permission model and incident owner; beta remains non-production.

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
- [Docker Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)
