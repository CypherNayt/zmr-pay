---
id: US-005
epic: EP-02
title: Allocate a Unique Payment Address
status: proposed
priority: MVP
milestone: v0.1.0
language: en
source_version: 1
---

# US-005 — Allocate a Unique Payment Address

## 1. User Story

**As a** merchant,  
**I want** to assign a different receiving address to every invoice,  
**So that** incoming payments can be attributed unambiguously to my orders.

## 2. Context

The Regtest experiment generated two distinct unified addresses from a watch-only wallet and detected a payment for invoice-001. Validity, ownership and allocation are separate concerns. Production Orchard behavior remains to be verified.

## 3. Scope

Define the AddressProvider contract, verify merchant/wallet context and network policy, reserve the allocation and durably associate it with the invoice. Preserve uniqueness through retries, concurrent requests and failures.

## 4. Out of Scope

Protocol decoding internals (US-002), actual wallet transport (EP-04), payment detection (EP-03), address reuse, seed handling and external spending.

## 5. Business Rules

- BR-01: Allocate only through the configured watch-only wallet belonging to the merchant; never use a caller-supplied destination to bypass allocation.
- BR-02: Validate returned address under US-002 and require trusted wallet context. Mainnet receiver policy must require Orchard; test fixtures may use allowed Sapling receivers.
- BR-03: Reserve each receiving address exclusively across invoices for the same network, including expired and failed allocations. Prevent overlapping permitted receiver identities even when encoded addresses differ.
- BR-04: An allocation retry must recover the previous reservation if known; if an outcome is ambiguous, reconcile or retire it before proceeding. Never issue an allocation as usable to two invoices.
- BR-05: Store the address exactly as validated; do not assume sequential diversifier indices or derive them in the invoice domain.

## 6. Domain Model

AddressProvider returns a validated allocation associated with network, merchant wallet context and stable reservation identity. InvoiceRepository or a dedicated reservation port enforces uniqueness atomically. Invoice receives a PaymentAddress; protocol receiver identity and wallet labels remain adapter concerns.

### Invariants

- INV-01: One issued invoice has one immutable PaymentAddress.
- INV-02: No two invoices share an eligible receiver on the same network.
- INV-03: Failed or expired invoices do not release an allocated address for reuse.

## 7. Acceptance Criteria

- [ ] AC-01: Two invoices created for the same merchant have distinct permitted receiver identities and addresses.
- [ ] AC-02: Reject a wrong-network, invalid or wrong-wallet allocation without issuing a payable invoice.
- [ ] AC-03: Reject duplicate or overlapping receiver allocations, including concurrent claims and claims against expired invoices.
- [ ] AC-04: Repeated creation or ambiguous allocation outcomes cannot cause an address to be assigned to different invoices.

## 8. BDD Scenarios

```gherkin
Feature: Allocate a Unique Payment Address

  Scenario: Allocate two addresses (AC-01)
    Given a configured merchant watch-only provider
    When two different invoices are created
    Then each invoice has a distinct permitted receiving address

  Scenario Outline: Reject an invalid allocation (AC-02)
    Given the provider returns <invalid allocation>
    When the allocation is validated
    Then invoice creation cannot complete
    Examples:
      | invalid allocation |
      | an address for another network |
      | an invalid encoding |
      | an allocation attributed to another merchant wallet |

  Scenario: Duplicate receiver after expiration (AC-03)
    Given an expired invoice with a reserved receiving identity
    When another invoice attempts to reserve the same identity
    Then the second reservation is rejected

  Scenario: Ambiguous provider outcome (AC-04)
    Given an allocation request timed out after reaching the provider
    When creation is retried
    Then the previous allocation is reconciled or retired
    And no receiving identity can be issued to two invoices
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Allocation policy and immutable address invariant | AC-01–02 |
| Application | Fake provider returning duplicate, invalid and ambiguous allocations | AC-01–04 |
| Integration | Atomic reservation under concurrency; RPC contract in EP-04; Orchard end-to-end before production | AC-02–04 |

## 10. Implementation Tasks

- [ ] Resolve blocking questions and agree on the contract.
- [ ] Write failing tests for the acceptance criteria.
- [ ] Implement the minimum behavior.
- [ ] Refactor and run checks.
- [ ] Track any adapter or network validation deferred to later epics.

## 11. Security & Privacy

Address substitution is a payment-integrity risk. Fail closed on wallet-context or network mismatch. Keep viewing keys and wallet authentication secrets outside the domain and logs.

## 12. Dependencies

US-002; creation orchestrated by US-004. EP-04 supplies the real watch-only adapter later. Proposed ADR-0007.

## 13. Open Questions

Verify Orchard receiver identity extraction, the wallet allocation/recovery contract and an atomic persistence mechanism. Decide whether labels can serve as stable correlation keys; do not assume wallet RPC idempotency.

## 14. Definition of Done

- [ ] All story acceptance criteria and relevant failure tests pass.
- [ ] Deferred production integration work is explicitly tracked.
- [ ] Formatting, lint and tests pass.
- [ ] Relevant ADRs and documentation are updated.
- [ ] Pull request is reviewed and merged.

## 15. References

- [Epic](../epics/EP-02-invoice-management.md)
- [Domain Foundations](../epics/EP-01-domain-foundations.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
