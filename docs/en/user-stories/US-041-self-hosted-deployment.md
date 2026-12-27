---
id: US-041
epic: EP-10
title: Deploy a Self-Hosted Instance
status: proposed
priority: MVP
milestone: v0.4.0
language: en
source_version: 1
---

# US-041 — Deploy a Self-Hosted Instance

## 1. User Story

**As a** self-hosting operator,  
**I want** a reproducible and isolated deployment,  
**So that** I can run the gateway without handing control of funds to another service.

## 2. Context

The verified Regtest setup uses zecnerod RPC 127.0.0.1:28443 (cookie) and watch-only wallet RPC 127.0.0.1:28735 (bearer). This is a local development baseline, not a production deployment. Mainnet is Orchard-only; the previous Sapling test does not establish Mainnet compatibility.

## 3. Scope

Provide a documented host-native Linux reference profile first, plus proposed OCI image and Docker Compose profile for gateway and persistence after transport review. Describe requirements, exact supported versions/digests, build from committed Cargo.lock, install, startup, configuration validation, shutdown and troubleshooting. No production funds in v0.4.0 beta. Run unprivileged with persistent private storage. Expose only required authenticated HTTPS merchant endpoints (or loopback for local test); keep database, wallet RPC, node RPC, administrative and metrics interfaces private.

A container's loopback is not the host loopback. Do not solve connectivity by publicly binding either RPC or indiscriminately enabling --allow-non-loopback. Prefer host-native same-host processes; a reviewed shared private network namespace or authenticated local relay may be evaluated only with actual wallet/node compatibility and network isolation tests. No implicit host-network or TLS bypass. Maintain distinct network-specific configuration, wallet files, cookie/token paths, persistent data and listener ports. Explicitly verify node/wallet/network identity before entering readiness. Document wallet ownership, process startup order, catch-up, and how to stop without deleting volumes. The merchant spending wallet stays outside the gateway. Compose profile is not accepted until connectivity and isolation actually work.

## 4. Out of Scope

Managed hosting, Kubernetes, high availability, production launch, wallet creation with spending secrets, a public RPC proxy.

## 5. Business Rules

- BR-01: Default to explicit Regtest for tutorials and safe local use; no silent network fallback.
- BR-02: Only the watch-only wallet is accessible from the gateway; merchant signing wallet is external.
- BR-03: No wallet/node RPC, database or metrics port is published to the public internet.
- BR-04: Use immutable versioned artifacts, non-root processes, minimal privileges and persistent state.
- BR-05: A restart preserves configuration and data; readiness requires validated identity and current observation.

## 6. Domain Model

DeploymentProfile, NetworkIdentity, DependencyEndpoint, RuntimeConfig, ReleaseManifest and persistent StorageBinding.

### Invariants

- INV-01: All persisted identities and network choices agree before writes.
- INV-02: Wallet signing material is never required by gateway startup.
- INV-03: Only selected public endpoints are reachable externally.

## 7. Acceptance Criteria

- [ ] AC-01: A fresh isolated Regtest installation starts the supported stack from a documented pinned release.
- [ ] AC-02: Misconfigured network, endpoint or wallet identity fails closed with a sanitized operator error.
- [ ] AC-03: External network tests cannot reach private RPC, database or protected metrics; internal authorized connections succeed.
- [ ] AC-04: Stop, recreate and restart preserve invoices, addresses, cursor and pending delivery intent.
- [ ] AC-05: The runbook covers permissions, dependency catch-up, graceful shutdown, diagnostics and the validated host/container boundary.

## 8. BDD Scenarios

```gherkin
Feature: Safe self-hosting
  Scenario: Repeatable install (AC-01)
    Given a clean supported Linux test host and pinned artifacts
    When the operator follows the installation runbook
    Then the Regtest gateway starts and reports its verified dependencies
  Scenario: Incorrect network (AC-02)
    Given a wallet or state identity inconsistent with configuration
    When the gateway starts
    Then state-changing operations are unavailable
  Scenario: Network isolation (AC-03)
    Given the supported deployment is running
    When an external client probes private services
    Then no private RPC, database or metrics interface is reachable
    And only authorized internal connections work
  Scenario: Recreate without losing data (AC-04)
    Given a committed invoice and queued delivery
    When services are stopped and recreated using the same persistent state
    Then the original identifiers and delivery intent remain
  Scenario: Dependency catch-up (AC-05)
    Given a node or wallet is still catching up
    When the operator follows the documented checks
    Then the gateway distinguishes readiness from liveness
    And no payment is presented as currently verified on stale evidence
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Integration | Fresh install, pinned dependencies, network mismatch | AC-01–02 |
| Security | External reachability and least privilege | AC-03 |
| E2E | Recreate, persistent state and catch-up | AC-04–05 |

## 10. Implementation Tasks

- [ ] Write host-native reference runbook and config validation first.
- [ ] Prototype Docker build and Compose with dedicated volumes and reviewed private transport.
- [ ] Add reproducible Regtest deployment and negative network tests to CI or documented test harness.
- [ ] Document shutdown/recovery and tested version matrix.

## 11. Security & Privacy

No root, privileged mode, host Docker socket, embedded token, public RPC or default production deployment. Public HTTPS terminates at a reviewed proxy; trust forwarded headers only from that proxy. Verify access from outside the host.

## 12. Dependencies

EP-03–06; US-042–046; verified node/wallet versions and private transport.

## 13. Open Questions

Approve host-native service manager and Compose transport profile, supported Linux architectures, TLS setup and deployment resource budgets.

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
