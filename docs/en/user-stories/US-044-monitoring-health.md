---
id: US-044
epic: EP-10
title: Monitor Health and Payment Operations
status: proposed
priority: MVP
milestone: v0.4.0
language: en
source_version: 1
---

# US-044 — Monitor Health and Payment Operations

## 1. User Story

**As a** operator,  
**I want** to see service health and observation freshness,  
**So that** I can diagnose failures before relying on an incorrect payment state.

## 2. Context

An RPC process listening on a port does not prove a wallet is synced or that payment evidence is current. Health must distinguish service availability from settlement confidence.

## 3. Scope

Define minimal liveness and operation-specific readiness, with authenticated private diagnostics. Distinguish process alive, storage reachable/writable, validated dependency network, wallet scan progress and observation freshness, reconciliation required, webhook queue delay and maintenance. During catch-up or reorg, never present old Paid as current verification; retain historical evidence with explicit freshness and follow EP-03 correction rules. A webhook outage need not stop observation but must alert and preserve durable queue. Expose bounded metrics: RPC errors/latency, storage errors, last successful observation age, scan lag where reliable, queue depth/oldest age, failed delivery counts, disk capacity and recovery state. No addresses, txids, invoice IDs, merchant labels, memos, raw amounts or tokens in public health/metric labels. Structured sanitized logs with correlation IDs in protected operator channel; minimal unauthenticated health if needed. Alerts and runbook include threshold configuration, escalation, false positives and recovery checks. Don't restart a healthy process simply because a remote dependency is catching up. Graceful shutdown stops accepting work, drains or releases leases, persists committed results and allows bounded restart.

## 4. Out of Scope

Full observability SaaS, publicly exposed merchant metrics, high-cardinality payment analytics, SLA guarantees.

## 5. Business Rules

- BR-01: Liveness does not imply readiness or payment finality.
- BR-02: Readiness is scoped to the operation and checks storage, identity and fresh evidence as appropriate.
- BR-03: External failures alert without destructive restart loops.
- BR-04: Metrics and logs minimize sensitive data and cardinality.
- BR-05: Shutdown preserves committed records and pending delivery intent.

## 6. Domain Model

HealthSnapshot, OperationReadiness, ObservationFreshness, AlertRule, MaintenanceState, RecoveryStatus.

### Invariants

- INV-01: Stale evidence is never reported as currently verified.
- INV-02: Queue loss is not masked by successful HTTP liveness.
- INV-03: Public health exposes no financial or private operational details.

## 7. Acceptance Criteria

- [ ] AC-01: Liveness stays healthy during dependency catch-up while affected readiness is false.
- [ ] AC-02: Node/wallet failure, stale or corrected evidence, and storage outage trigger correct readiness and operator status.
- [ ] AC-03: Webhook backlog/delivery failure alerts without losing queued events or incorrectly stopping healthy observation.
- [ ] AC-04: Protected metrics and redacted logs contain no sensitive payment dimensions; documented thresholds produce useful alerts.
- [ ] AC-05: Graceful termination or forced kill recovers durable work and exposes correct status after restart.

## 8. BDD Scenarios

```gherkin
Feature: Operational visibility
  Scenario: Wallet catching up (AC-01)
    Given the process is alive but wallet scanning is behind
    When health is queried
    Then liveness is healthy and settlement readiness is false
  Scenario: Stale payment evidence (AC-02)
    Given a previously Paid invoice and failed observation refresh
    When a current invoice status is requested
    Then freshness is reported as degraded
    And historical Paid is not asserted as current evidence
  Scenario: Delivery backlog (AC-03)
    Given the webhook destination is unavailable
    When the queue exceeds the configured age threshold
    Then a protected alert is raised and delivery intent remains durable
  Scenario: Private diagnostics (AC-04)
    Given a payment with synthetic sensitive metadata
    When metrics, public health and normal logs are inspected
    Then sensitive payment labels and secrets are absent
  Scenario: Stop during work (AC-05)
    Given an active observer or dispatcher with committed work
    When the service stops or is killed
    Then restart recovers persisted work without duplicate credit
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Readiness, freshness and alert mapping | AC-01–03 |
| Integration | Dependency failures, queue and graceful stop | AC-01–03,05 |
| Security | Public/private diagnostics and redaction | AC-04 |
| Regtest E2E | Recovery, reconciliation and stale evidence | AC-02,05 |

## 10. Implementation Tasks

- [ ] Define operation readiness matrix and safe health response contract.
- [ ] Add observation, storage and delivery metrics and protected log redaction.
- [ ] Write alert thresholds and runbook for recovery and catch-up.
- [ ] Test shutdown, kill, backlog and dependency failure.

## 11. Security & Privacy

Restrict diagnostics to operator role/private interface. Public health reveals only coarse status, no exceptions, chain details or payment data. Correlation logs require restricted retention.

## 12. Dependencies

EP-03–06; US-041–043; US-045 recovery gates.

## 13. Open Questions

Approve freshness and queue-age thresholds per profile, alert destination and metric format; define how merchant APIs communicate stale evidence consistently.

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
- [EP-06](../epics/EP-06-webhook-notifications.md)
