---
id: US-004
epic: EP-02
title: Create an Invoice
status: proposed
priority: MVP
milestone: v0.1.0
language: en
source_version: 1
---

# US-004 — Create an Invoice

## 1. User Story

**As a** merchant,  
**I want** to create an invoice for an exact amount of ZMR,  
**So that** I can request a payment for an order without surrendering custody of my funds.

## 2. Context

An invoice is the merchant-owned aggregate defining a payment request. A successful creation exposes an assigned receiving address. The domain core can be exercised with in-memory ports while the actual wallet and durable storage are integrated later.

## 3. Scope

Create and retrieve a durable invoice identity, expected amount, merchant identity, network, creation time, expiry and allocated address. Support idempotent creation at the application boundary.

## 4. Out of Scope

HTTP endpoints and authentication (EP-05), wallet RPC implementation (EP-04), deposit accounting (EP-03), fiat conversion and refunds.

## 5. Business Rules

- BR-01: The expected amount is strictly positive and uses MonetaryAmount; a zero value can exist in EP-01 but is invalid for an invoice.
- BR-02: Validate the request and merchant context before allocating an address.
- BR-03: Assign a unique InvoiceId; set creation time once from a trusted clock; require expiry strictly later than creation.
- BR-04: An invoice is returned as successfully created only after its valid address and immutable terms have been committed.
- BR-05: Scope the idempotency key to the merchant. Replaying the same normalized request returns the same committed invoice; reusing the key with different terms returns a conflict. An ambiguous timeout is reconciled before another allocation is attempted.

## 6. Domain Model

Invoice is the proposed aggregate root. InvoiceId, MerchantId, MonetaryAmount, Network and PaymentAddress are value objects or validated identifiers. Clock, AddressProvider and InvoiceRepository are application ports. An internal creation reservation may exist before a complete invoice is committed.

### Invariants

- INV-01: The expected amount is greater than zero.
- INV-02: Identity, merchant, network, expected amount, receiving address, creation instant and expiry are immutable after successful creation.
- INV-03: A visible invoice has exactly one assigned address and starts with no accounted deposits.

## 7. Acceptance Criteria

- [ ] AC-01: Create a 5 ZMR invoice with a future expiry and return its ID, address, amount, timestamps and Pending settlement.
- [ ] AC-02: Reject zero, invalid amount or non-future expiry before allocating an address.
- [ ] AC-03: Return no successful invoice when allocation or persistence fails.
- [ ] AC-04: Replay the same merchant-scoped key and request without allocating another address or creating another invoice; reject a conflicting request. Concurrent requests and lost responses must obey the same rule.

## 8. BDD Scenarios

```gherkin
Feature: Create an Invoice

  Scenario: Create a payable invoice (AC-01)
    Given a merchant and an available address provider
    And a fixed clock before the requested expiry
    When an invoice for 5 ZMR is created
    Then its expected amount is 500000000 zatoshis
    And it has an assigned address and Pending settlement
    And the invoice can be retrieved by its ID

  Scenario Outline: Reject invalid terms (AC-02)
    Given a request with <invalid terms>
    When creation is attempted
    Then the request is rejected
    And no payment address is allocated
    Examples:
      | invalid terms |
      | zero amount |
      | negative amount |
      | expiry equal to creation time |
      | expiry before creation time |

  Scenario: Persistence failure (AC-03)
    Given an address has been allocated
    When committing the invoice fails
    Then no successful invoice is returned
    And the allocation remains reserved or retired for recovery

  Scenario: Replay a committed request (AC-04)
    Given a committed invoice for a merchant and creation key
    When the merchant repeats the same normalized request
    Then the original invoice is returned
    And no additional address is allocated

  Scenario: Conflicting replay (AC-04)
    Given a committed invoice for a merchant and creation key
    When the merchant reuses the key with a different amount
    Then a conflict is returned
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Invoice invariants and validation before side effects | AC-01–02 |
| Application | In-memory fake ports, failure injection, idempotency and concurrent retry simulation | AC-01–04 |
| Integration | Durable repository concurrency and recovery once an adapter exists | AC-03–04 |

## 10. Implementation Tasks

- [ ] Resolve blocking questions and agree on the contract.
- [ ] Write failing tests for the acceptance criteria.
- [ ] Implement the minimum behavior.
- [ ] Refactor and run checks.
- [ ] Track any adapter or network validation deferred to later epics.

## 11. Security & Privacy

Never accept spending keys. Derive merchant identity from the authenticated application context when authentication exists. Do not expose a partially committed invoice or sensitive idempotency keys in logs.

## 12. Dependencies

US-001, US-002, US-005 and US-007. The interfaces can be implemented together; actual wallet RPC and persistent adapters are deferred to their respective milestones.

## 13. Open Questions

Choose InvoiceId and MerchantId representations. Define canonical request comparison, idempotency retention and crash recovery in an ADR. Select protocol amount bounds in EP-01. Confirm the production persistence strategy before declaring durable creation complete.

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
