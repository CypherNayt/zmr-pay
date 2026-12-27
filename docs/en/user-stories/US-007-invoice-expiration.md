---
id: US-007
epic: EP-02
title: Define Invoice Expiration
status: proposed
priority: MVP
milestone: v0.1.0
language: en
source_version: 1
---

# US-007 — Define Invoice Expiration

## 1. User Story

**As a** merchant,  
**I want** to set a deadline for normal invoice payment,  
**So that** I can manage time-limited payment requests and identify payments that require review.

## 2. Context

A blockchain address can still receive funds when a business deadline has elapsed. Expiration and settlement need to coexist. The glossary’s original single-state diagram is provisional.

## 3. Scope

Define immutable expiry at creation, deterministic UTC time comparison and a queryable expiration indicator. Keep payment observation active after expiry.

## 4. Out of Scope

Precise late-payment attribution policy and settlement actions (US-014 and EP-03), automated refunds, invoice cancellation, extension and dynamic exchange-rate expiry.

## 5. Business Rules

- BR-01: Every MVP invoice has an explicit expiry instant strictly greater than its creation instant.
- BR-02: At now >= expires_at, the invoice deadline is reached. Use UTC instants and a trusted injectable clock rather than local date strings.
- BR-03: Expiration is independent of settlement. Reaching the deadline does not erase deposits, cancel an on-chain transfer, release an address or reverse a confirmed settlement.
- BR-04: Continue observing the assigned address after expiry. Exact lateness classification is deferred to US-014; do not infer payment arrival from current scan time alone.

## 6. Domain Model

ExpiresAt and creation instant are immutable terms on Invoice; ExpirationStatus (Open, Expired) is derived from Clock. SettlementStatus (Pending, PartiallyPaid, Confirming, Paid) is a separate proposed dimension, maintained by EP-03.

### Invariants

- INV-01: expires_at > created_at.
- INV-02: At the boundary the expiration indicator is Expired.
- INV-03: Expiry cannot change settlement totals or make an allocated address reusable.

## 7. Acceptance Criteria

- [ ] AC-01: Reject an expiry at or before creation.
- [ ] AC-02: Return Open just before the deadline and Expired at and after it using a deterministic clock.
- [ ] AC-03: Preserve settlement and amount totals when the deadline is reached, including already-paid invoices.
- [ ] AC-04: An expired invoice remains retrievable, its address remains reserved and observation remains enabled.

## 8. BDD Scenarios

```gherkin
Feature: Define Invoice Expiration

  Scenario: Reject invalid expiration (AC-01)
    Given creation time is 2030-01-01T10:00:00Z
    When expiration is set to the creation time
    Then creation fails with an invalid expiration error

  Scenario Outline: Compare the deadline (AC-02)
    Given an invoice expires at 2030-01-01T11:00:00Z
    When its clock reads <now>
    Then its expiration indicator is <indicator>
    Examples:
      | now                  | indicator |
      | 2030-01-01T10:59:59Z | Open      |
      | 2030-01-01T11:00:00Z | Expired   |
      | 2030-01-01T11:00:01Z | Expired   |

  Scenario: A paid invoice reaches its deadline (AC-03)
    Given an invoice with Paid settlement and 5 ZMR confirmed
    When its expiration deadline is reached
    Then its settlement remains Paid
    And its confirmed amount remains 500000000 zatoshis

  Scenario: Observe after expiration (AC-04)
    Given an expired invoice
    When its owner retrieves it
    Then its assigned address remains reserved
    And it remains eligible for payment observation
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Clock boundary, invalid timestamps and independent states | AC-01–03 |
| Application | Retrieval and address reservation after expiry | AC-04 |
| Integration | Late deposits and clock/chain-time policy in EP-03 | AC-04 |

## 10. Implementation Tasks

- [ ] Resolve blocking questions and agree on the contract.
- [ ] Write failing tests for the acceptance criteria.
- [ ] Implement the minimum behavior.
- [ ] Refactor and run checks.
- [ ] Track any adapter or network validation deferred to later epics.

## 11. Security & Privacy

Use a trusted clock and reject malformed or ambiguous timestamps. Do not rely on expiration to prevent funds arriving. No automatic refunds.

## 12. Dependencies

US-004, US-005, US-006 coordinate creation and retrieval; no cyclic implementation prerequisite is intended. US-014 specifies late payments.

## 13. Open Questions

Choose timestamp precision, API limits and clock-skew policy. Establish how an on-chain arrival is classified relative to expiry in US-014. A clock correction may change the derived indicator; operational policy remains open.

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
