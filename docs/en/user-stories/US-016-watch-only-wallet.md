---
id: US-016
epic: EP-04
title: Use a Watch-Only Wallet
status: proposed
priority: MVP
milestone: v0.2.0
language: en
source_version: 1
---

# US-016 — Use a Watch-Only Wallet

## 1. User Story

**As an** operator,  
**I want** to configure an isolated merchant watch-only wallet for receiving addresses and deposits,  
**So that** the gateway can observe payments without being able to spend merchant funds.

## 2. Context

The Regtest merchant exported an incoming viewing key, imported it into merchant-watch.wallet, generated distinct unified addresses and detected a Sapling payment while merchant.wallet received the funds. The service was explicitly run with the watch-only wallet. An RPC token by itself does not prove those properties for a different endpoint.

## 3. Scope

Specify onboarding, network and merchant binding, watch-only provenance, receiver allocation/reconciliation, protected credentials, birthday/scan coverage and operational ownership. Merchant spending wallet remains external.

## 4. Out of Scope

Wallet custody, key recovery or spending, automatic refunds, remote hosted wallet service, direct implementation of Orchard cryptography and production key backup service.

## 5. Business Rules

- BR-01: The merchant creates and retains the spending wallet outside ZMR Pay. Import only the incoming viewing key into an isolated wallet service where supported; do not ask for seed phrases, private spending keys or full viewing keys when incoming-only is sufficient.
- BR-02: Treat the viewing key, wallet files, token and metadata as sensitive. The application stores only a reference to its configured service credentials; keep plaintext secrets out of Git, logs and API responses.
- BR-03: Bind merchant, network, wallet context and expected receiver derivation/identity using trusted provisioning evidence. Do not infer watch-only capability or network from endpoint URL, address prefix or RPC authentication alone. If evidence is insufficient, refuse readiness.
- BR-04: Check allocation against US-005: validate returned receiver identity and scope, ensure uniqueness and persist reservation before issuing invoices. Unknown mutation outcomes require address-book reconciliation or safe retirement.
- BR-05: Persist the wallet identity and scan-start/birthday evidence required for all issued invoices. If wallet identity changes or prior coverage cannot be proved, halt settlement and require recovery.
- BR-06: Mainnet policy must use Orchard receivers in unified addresses. Regtest Sapling remains a compatibility test only. Validate an actual Orchard deposit and merchant availability in a representative network before production.

## 6. Domain Model

WalletBinding (MerchantId, Network, wallet identity and scan-start metadata), WalletProvisioningEvidence, AddressProvider and WalletReadiness. The operator owns the wallet service lifecycle; the domain receives validated addresses/observations.

### Invariants

- INV-01: Gateway software never possesses a spending key.
- INV-02: Issued addresses are linked to one merchant wallet context and network.
- INV-03: Changing or unverifiable wallet identity cannot silently redirect invoices or deposits.

## 7. Acceptance Criteria

- [ ] AC-01: Provision an isolated Regtest incoming-viewing-key wallet and confirm its provenance; two allocations are distinct and a test payment is visible to the merchant spending wallet.
- [ ] AC-02: A known spending-capable, wrong-network or unverifiable wallet configuration is rejected for readiness.
- [ ] AC-03: Invalid or duplicate allocations never produce a payable invoice; ambiguous allocation results are reconciled or retired.
- [ ] AC-04: Secrets remain outside application logs, repository and public API; token rotation is handled without resetting deposit identity.
- [ ] AC-05: A changed wallet binding or missing scan coverage suspends settlement until recovery is validated.

## 8. BDD Scenarios

```gherkin
Feature: Use a Watch-Only Wallet

  Scenario: Isolated watch-only provisioning (AC-01)
    Given a merchant spending wallet outside the gateway
    And a separate wallet imported from its incoming viewing key
    When provisioning evidence is validated and two invoices allocate receivers
    Then the two receivers are distinct
    And a payment to the first receiver is detected by the watch-only wallet
    And the merchant sees the funds in its own wallet

  Scenario Outline: Reject an unsafe binding (AC-02)
    Given a wallet binding with <problem>
    When readiness is evaluated
    Then the gateway is not ready to issue invoices or settle payments
    Examples:
      | problem |
      | spending-capable wallet |
      | wrong network |
      | missing watch-only provenance |

  Scenario: Duplicate receiver or uncertain allocation (AC-03)
    Given an existing invoice has reserved a receiver
    When a new allocation is reported with that receiver
    Then no new payable invoice is issued
    When an allocation outcome is unknown
    Then recovery or retirement is required before proceeding

  Scenario: Token rotation (AC-04)
    Given the same validated wallet binding and a stored checkpoint
    When credentials are rotated through protected configuration
    Then the wallet identity and checkpoint scope remain unchanged
    And neither token appears in diagnostics

  Scenario: Wallet replacement (AC-05)
    Given invoices issued from a previously verified wallet
    When the configured wallet identity changes
    Then new settlement decisions are suspended
    And verified recovery is required
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Binding validation and allocation policy | AC-02–03, AC-05 |
| Integration | Provisioning evidence, secret handling and credential rotation | AC-02–05 |
| End-to-end | Regtest incoming-only import; two addresses; test merchant payment; separate Orchard validation | AC-01, AC-03 |

## 10. Implementation Tasks

- [ ] Review the domain rules and resolve blocking questions.
- [ ] Write failing tests with synthetic observations and deterministic chain state.
- [ ] Implement the minimum behavior.
- [ ] Refactor; run tests, formatting and lint.
- [ ] Verify applicable real wallet and storage contracts before release.

## 11. Security & Privacy

Watch-only still reveals financial metadata. Do not use a test wallet for real funds or assume a bearer token makes a spending-capable service safe. Operator-controlled provisioning must be documented and reviewed.

## 12. Dependencies

US-002, US-005, US-015; US-017/US-018 maintain scan coverage. Proposed ADR-0003 and ADR-0007.

## 13. Open Questions

Determine whether the wallet exposes a trustworthy watch-only/network/identity status via RPC and how to bind it to provisioning evidence; do not invent a status method. Determine how incoming-only key provenance and address-book recovery can be checked without disclosing secrets in application logs.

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
