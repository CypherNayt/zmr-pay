---
id: US-001
epic: EP-01
title: Monetary Amount
status: proposed
priority: MVP
milestone: v0.1.0
language: en
source_version: 1
---

# US-001 — Monetary Amount

## 1. User Story

**As a** merchant,  
**I want** to represent amounts exactly,  
**So that** invoice accounting never introduces rounding errors.

## 2. Context

The wallet reports integer atomic units.

## 3. Scope

Construct atomic amounts, convert whole ZMR, parse decimal strings and perform checked addition/subtraction.

## 4. Out of Scope

Fees, exchange rates, invoice settlement and display localization.

## 5. Business Rules

- BR-01: One ZMR equals 100,000,000 zatoshis; reject negative values, excess precision and overflow.

## 6. Domain Model

MonetaryAmount; proposed private u64 representation, not a protocol supply limit.

### Invariants

- INV-01: Amounts are non-negative integers; arithmetic never wraps or rounds.

## 7. Acceptance Criteria

- [ ] AC-01: Convert 5 ZMR to 500000000 zatoshis.
- [ ] AC-02: Parse 0.00000001 exactly; reject 0.000000001 and negative inputs.
- [ ] AC-03: Addition and subtraction return explicit errors on overflow or underflow.

## 8. BDD Scenarios

```gherkin
Feature: Monetary Amount

  Scenario: Exact conversion (AC-01)
    Given a whole amount of 5 ZMR
    When converted to zatoshis
    Then the amount is 500000000

  Scenario: Decimal precision (AC-02)
    Given the decimal string "0.00000001"
    When parsed
    Then the amount is 1 zatoshi

  Scenario Outline: Invalid decimal (AC-02)
    When the amount "<input>" is parsed
    Then an invalid amount error is returned
    Examples:
      | input |
      | -1 |
      | 0.000000001 |

  Scenario: Overflow (AC-03)
    Given the maximum representable amount
    When one zatoshi is added
    Then an overflow error is returned

  Scenario: Underflow (AC-03)
    Given zero zatoshis
    When one zatoshi is subtracted
    Then an underflow error is returned
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Domain behavior and boundary failures | AC-01–03 |
| Integration | Not required for pure arithmetic | N/A |

## 10. Implementation Tasks

- [ ] Resolve blocking questions.
- [ ] Write failing tests.
- [ ] Implement minimum behavior.
- [ ] Refactor and run checks.

## 11. Security & Privacy

Treat external inputs as untrusted. Return explicit errors; do not log secrets or real customer addresses.

## 12. Dependencies

None; ADR-0004 proposed reference.

## 13. Open Questions

Confirm protocol-specific maximum and decimal grammar before approval.

## 14. Definition of Done

- [ ] All acceptance criteria and failure tests pass.
- [ ] Formatting, lint and tests pass.
- [ ] Relevant ADRs and documentation updated.
- [ ] Reviewed and merged.

## 15. References

- [Epic](../epics/EP-01-domain-foundations.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
