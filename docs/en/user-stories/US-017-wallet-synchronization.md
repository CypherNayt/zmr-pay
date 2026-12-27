---
id: US-017
epic: EP-04
title: Verify Wallet Synchronization
status: proposed
priority: MVP
milestone: v0.2.0
language: en
source_version: 1
---

# US-017 — Verify Wallet Synchronization

## 1. User Story

**As an** operator,  
**I want** to verify whether the wallet and chain evidence are sufficiently synchronized,  
**So that** the gateway never declares a missing or settled payment from an incomplete scan.

## 2. Context

In the local list_deposits response, catching_up was false, scanned_height was 125, horizon_height was 105, minconf was 21 and more was false. A prior test at genesis showed that a successful RPC reply may still lack useful coverage. Regtest getblockchaininfo reported chain=test; network identity cannot depend on that label alone.

## 3. Scope

Define read-only readiness and observation availability from wallet scan coverage, verified node identity, canonical chain state, snapshot coherence, page completeness, freshness and errors.

## 4. Out of Scope

Running miners, changing the mainnet node, deriving consensus from scratch, relying on public explorer alone, settlement policy (US-009).

## 5. Business Rules

- BR-01: Use trusted configured network identity with verified chain/genesis evidence for the deployment. Compare wallet binding with node context; do not rely on chain=test or address prefix alone. The observed Regtest genesis is fixture evidence for that configuration, not a universal Regtest identifier.
- BR-02: Distinguish wallet scan height, chain tip, confirmation horizon and pagination. A horizon can be below the scanned tip because of the confirmation filter; it is not automatically a synchronization failure.
- BR-03: Require a coherent, fresh, complete snapshot for new settlement decisions. Validate height/hash membership and coverage for the requested interval, including pagination; catching_up=false alone is insufficient.
- BR-04: For a selected chain snapshot, verify that canonical evidence and wallet observations agree. Recheck anchors after paginated reads or restart/reorg; if the view changes, invalidate or reconcile affected data before commit.
- BR-05: Represent readiness with explicit available/catching-up/stale/unavailable/mismatch conditions (names provisional). Preserve previous data as historical when current evidence is absent. Never treat missing data as zero received.
- BR-06: Use bounded polling with backoff and observable freshness; test Regtest without imposing public-network peer or tip-age rules that would make private chains permanently unavailable. Production freshness and health thresholds require documented policy.

## 6. Domain Model

NodeEvidenceProvider, WalletScanState, ObservationAvailability, ChainSnapshot and readiness evaluator sit in the application/integration layer. The PaymentObserver port returns coherent evidence or an explicit unavailable result. The invoice aggregate remains pure.

### Invariants

- INV-01: A stale or incomplete observation cannot authorize a new Paid decision.
- INV-02: Network and wallet context are verified before using observations.
- INV-03: Scan horizon, cursor and chain tip are not interchangeable.

## 7. Acceptance Criteria

- [ ] AC-01: A coherent fixture with scanned_height 125, horizon_height 105, minconf 21, catching_up false and verified tip 125 is recognized as covering the relevant confirmation interval after all pages are processed.
- [ ] AC-02: A wallet behind the required scan range, catching up, missing required evidence, mismatched network or stale anchor returns non-current readiness.
- [ ] AC-03: A changed canonical anchor during pagination invalidates the batch or triggers reconciliation; no checkpoint is advanced for unverified coverage.
- [ ] AC-04: RPC failure or unavailable node produces an explicit historical/unavailable view, never an inferred zero balance.

## 8. BDD Scenarios

```gherkin
Feature: Verify Wallet Synchronization

  Scenario: Confirmation horizon differs from scan height (AC-01)
    Given a verified canonical tip at height 125
    And a coherent wallet page with scanned_height 125
    And minconf 21, horizon_height 105, catching_up false and more false
    And prior coverage and current anchors are verified
    When readiness is evaluated for the 21-confirmation interval
    Then the interval is available
    And horizon 105 is not treated as a lagging scan

  Scenario Outline: Reject incomplete evidence (AC-02, AC-04)
    Given a stored invoice snapshot
    When the next observation has <condition>
    Then no new Paid decision is authorized
    And the previous snapshot is explicitly historical
    Examples:
      | condition |
      | catching_up true |
      | scan behind required coverage |
      | missing scan metadata |
      | wrong network |
      | stale canonical anchor |
      | RPC timeout |
      | unavailable node |

  Scenario: Tip divergence during pagination (AC-03)
    Given a paginated scan anchored to a verified chain view
    When a page arrives after a canonical anchor has changed
    Then the affected coverage must be verified or reconciled again
    And no unverified checkpoint is advanced
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Readiness, scan boundary and error classification | AC-01–04 |
| Application | Fake node/wallet snapshots and changing anchors | AC-02–04 |
| End-to-end | Regtest scan, delayed wallet and node outage; public Testnet readiness validation | AC-01–04 |

## 10. Implementation Tasks

- [ ] Review the domain rules and resolve blocking questions.
- [ ] Write failing tests with synthetic observations and deterministic chain state.
- [ ] Implement the minimum behavior.
- [ ] Refactor; run tests, formatting and lint.
- [ ] Verify applicable real wallet and storage contracts before release.

## 11. Security & Privacy

Do not trust height alone or an empty result as proof. Separate read-only node credentials from wallet credentials; minimize their privileges and exposure.

## 12. Dependencies

US-015, US-016, US-008, US-009, US-012. Proposed ADR-0011.

## 13. Open Questions

Verify wallet scan metadata for every supported wallet release, node health/identity evidence and scan horizon semantics at minconf 1 and 21. Decide freshness and poll intervals for Regtest versus public networks. Establish how to obtain coherent scan/tip anchors from actual APIs.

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
