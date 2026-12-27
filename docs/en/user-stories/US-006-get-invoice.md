---
id: US-006
epic: EP-02
title: Consult an Invoice
status: proposed
priority: MVP
milestone: v0.1.0
language: en
source_version: 1
---

# US-006 — Consult an Invoice

## 1. User Story

**As a** merchant,  
**I want** to retrieve an invoice and its current status by its identifier,  
**So that** I can determine what a customer owes and track payment progress.

## 2. Context

An invoice is a persisted business record. A read should return one coherent snapshot without requiring a fresh blockchain scan. EP-03 will compute settlement from observed deposits.

## 3. Scope

Define a merchant-scoped query and a stable read model containing immutable terms, amount summaries, expiration and settlement indicators and observation availability.

## 4. Out of Scope

REST serialization and authentication implementation (EP-05), public checkout (EP-08), settlement calculations (EP-03) and transaction history exports.

## 5. Business Rules

- BR-01: Retrieve only an invoice belonging to the requesting merchant context. Missing and other-merchant IDs yield the same not-found outcome.
- BR-02: Return a consistent snapshot with ID, address, network, expected amount, received amount, confirmed amount, creation and expiration, settlement and expiration indicators.
- BR-03: Initial settlement is Pending; initial received and confirmed amounts are zero until deposits are accounted for.
- BR-04: If observation freshness is unknown or unavailable, expose it explicitly; stored status alone does not establish current chain settlement.

## 6. Domain Model

InvoiceRepository provides a scoped lookup. InvoiceView is a read model separate from the aggregate. SettlementStatus, expiration indicator and observation availability are distinct fields. Names and wire format remain provisional.

### Invariants

- INV-01: Read operations do not mutate invoice terms or allocate addresses.
- INV-02: A view never leaks another merchant’s invoice.
- INV-03: Returned amounts are exact atomic units and confirmed amount cannot exceed received amount within the same canonical snapshot.

## 7. Acceptance Criteria

- [ ] AC-01: Retrieve a committed invoice for its owner with exact persisted terms and initial zero totals.
- [ ] AC-02: Return not found for missing or unauthorized invoice IDs without leaking existence.
- [ ] AC-03: Return a consistent snapshot without creating an address or querying the blockchain synchronously.
- [ ] AC-04: Expose unavailable or stale observation state separately from settlement; never imply that an unknown state proves no payment.

## 8. BDD Scenarios

```gherkin
Feature: Consult an Invoice

  Scenario: Retrieve an owned invoice (AC-01, AC-03)
    Given a newly committed invoice for 5 ZMR
    When its owner retrieves it
    Then its immutable terms match the committed invoice
    And its initial received and confirmed amounts are zero
    And no new address is allocated

  Scenario Outline: Hide inaccessible invoices (AC-02)
    Given <invoice context>
    When a merchant retrieves the invoice
    Then not found is returned
    Examples:
      | invoice context |
      | an unknown invoice ID |
      | an invoice owned by another merchant |

  Scenario: Read while the observer is unavailable (AC-04)
    Given a committed invoice and unavailable payment observation
    When its owner retrieves the invoice
    Then the stored snapshot is returned
    And observation availability is reported as unavailable
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Read model invariants and atomic amount fields | AC-01, AC-04 |
| Application | Scoped lookup, read-only ports and unavailable observer | AC-01–04 |
| Integration | Repository isolation and consistent snapshots; API authorization in EP-05 | AC-02–03 |

## 10. Implementation Tasks

- [ ] Resolve blocking questions and agree on the contract.
- [ ] Write failing tests for the acceptance criteria.
- [ ] Implement the minimum behavior.
- [ ] Refactor and run checks.
- [ ] Track any adapter or network validation deferred to later epics.

## 11. Security & Privacy

Treat identifiers as untrusted. Enforce merchant scoping at the port boundary and eventual API layer. Do not expose raw wallet data, secrets or other merchants’ information.

## 12. Dependencies

US-004, US-007. EP-03 supplies actual settlement summaries and observation freshness.

## 13. Open Questions

Define freshness semantics and snapshot versioning with EP-03. Decide the external response schema in EP-05.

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
