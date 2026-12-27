---
id: US-002
epic: EP-01
title: Payment Address
status: proposed
priority: MVP
milestone: v0.1.0
language: en
source_version: 1
---

# US-002 — Payment Address

## 1. User Story

**As a** merchant,  
**I want** to accept only valid receiving addresses for the configured network,  
**So that** invalid destinations are rejected before invoicing.

## 2. Context

Address validity is distinct from ownership and allocation.

## 3. Scope

Decode addresses using protocol-compatible tooling; validate network and supported receiver policy.

## 4. Out of Scope

Address allocation, ownership verification and spending.

## 5. Business Rules

- BR-01: Reject malformed encodings, wrong networks and unsupported receiver types; never infer validity from prefix alone.

## 6. Domain Model

PaymentAddress and Network; validated construction; decoder boundary if needed.

### Invariants

- INV-01: An accepted address satisfies the configured network and receiver policy.

## 7. Acceptance Criteria

- [ ] AC-01: Accept a valid fixture for the configured network.
- [ ] AC-02: Reject malformed or wrong-network fixtures.
- [ ] AC-03: Reject unsupported receiver policy without silently falling back.

## 8. BDD Scenarios

```gherkin
Feature: Payment Address

  Scenario: Valid address (AC-01)
    Given a protocol-valid Regtest address with an allowed receiver
    When validated for Regtest
    Then a payment address is returned

  Scenario: Wrong network (AC-02)
    Given a valid Mainnet address
    When validated for Regtest
    Then a network mismatch error is returned

  Scenario: Invalid checksum (AC-02)
    Given an address fixture with a corrupted checksum
    When validated
    Then an invalid address error is returned

  Scenario: Unsupported receiver (AC-03)
    Given a valid address with no permitted receiver
    When validated
    Then an unsupported receiver error is returned
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Domain behavior and boundary failures | AC-01–03 |
| Integration | Protocol fixtures and adapter contract where applicable | AC-01–03 |

## 10. Implementation Tasks

- [ ] Resolve blocking questions.
- [ ] Write failing tests.
- [ ] Implement minimum behavior.
- [ ] Refactor and run checks.

## 11. Security & Privacy

Treat external inputs as untrusted. Return explicit errors; do not log secrets or real customer addresses.

## 12. Dependencies

ADR-0007 proposed reference; protocol-compatible decoder and fixtures.

## 13. Open Questions

Verify exact network encodings, Orchard policy and library compatibility; testnet/regtest distinctions may require explicit configuration.

## 14. Definition of Done

- [ ] All acceptance criteria and failure tests pass.
- [ ] Formatting, lint and tests pass.
- [ ] Relevant ADRs and documentation updated.
- [ ] Reviewed and merged.

## 15. References

- [Epic](../epics/EP-01-domain-foundations.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
