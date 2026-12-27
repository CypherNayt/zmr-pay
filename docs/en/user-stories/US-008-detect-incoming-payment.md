---
id: US-008
epic: EP-03
title: Detect an Incoming Payment
status: proposed
priority: MVP
milestone: v0.2.0
language: en
source_version: 1
---

# US-008 — Detect an Incoming Payment

## 1. User Story

**As a** merchant,  
**I want** to automatically detect incoming deposits for an invoice,  
**So that** I can see when a customer has sent funds.

## 2. Context

The local watch-only RPC returned a Sapling deposit at block 105 with value 500000000, a composite output ID, address and block hash. This proves one Regtest flow; Orchard and failure semantics still need validation.

## 3. Scope

Ingest authenticated, validated canonical deposit observations, resolve their reserved receiver to exactly one merchant invoice and account for distinct outputs. Expose observer availability.

## 4. Out of Scope

Mempool credit, direct spending, wallet transport (EP-04), settlement threshold (US-009), replay (US-013) and public API.

## 5. Business Rules

- BR-01: Accept observations only from the configured network and trusted merchant wallet context. Require a positive atomic amount, valid DepositId and canonical inclusion evidence.
- BR-02: Match by validated, reserved receiver identity and merchant/network scope; a wallet label is only correlation metadata. Do not match by amount or memo.
- BR-03: Unknown, ambiguous or invalid destinations are quarantined or reported for review; they never credit an invoice.
- BR-04: Count a canonical on-chain output once, even if a transaction contains multiple outputs. Mempool-only observations do not contribute to accepted totals.
- BR-05: A stale, incomplete or failed scan must be surfaced as unavailable or catching up. Do not infer the absence of payment from it; do not make new settlement decisions until required evidence is available.

## 6. Domain Model

PaymentObserver port produces validated observations with DepositId, receiver, amount, inclusion block height/hash, wallet and network context. Deposit records feed invoice accounting. Adapter-specific cursor and pagination stay outside the aggregate.

### Invariants

- INV-01: A deposit is attributed to at most one invoice.
- INV-02: Amounts use checked integer arithmetic.
- INV-03: No claim of current settlement is made on incomplete evidence.

## 7. Acceptance Criteria

- [ ] AC-01: A canonical deposit of 5 ZMR addressed to invoice A is recorded for A only; invoice B is unaffected.
- [ ] AC-02: Multiple distinct outputs from one transaction are individually attributable and accounted for.
- [ ] AC-03: Invalid amounts, unknown receivers, wallet mismatch or ambiguous destinations never credit a payment.
- [ ] AC-04: An unavailable or incomplete observation is visible as such; a mempool-only payment is not credited.

## 8. BDD Scenarios

```gherkin
Feature: Detect an Incoming Payment

  Scenario: Detect a payment for one invoice (AC-01)
    Given two invoices with distinct receiving identities
    When a canonical deposit of 500000000 zatoshis arrives for invoice A
    Then invoice A records 500000000 zatoshis received
    And invoice B records zero

  Scenario: Multiple outputs in a transaction (AC-02)
    Given an invoice with two canonical outputs from the same transaction
    And the output values are 200000000 and 300000000 zatoshis
    When the outputs are accounted for
    Then the invoice has received 500000000 zatoshis

  Scenario Outline: Reject unsafe attribution (AC-03)
    Given an observation with <problem>
    When it is ingested
    Then no invoice is credited
    And the problem is available for operator review
    Examples:
      | problem |
      | zero amount |
      | unknown receiver |
      | ambiguous receiver |
      | wrong merchant wallet context |
      | wrong network |

  Scenario: Incomplete observation (AC-04)
    Given a stored invoice snapshot
    When the observer reports catching up
    Then the snapshot is marked as not current
    And no new paid decision is produced

  Scenario: Mempool only (AC-04)
    Given an invoice and a payment without canonical inclusion
    When the payment is observed
    Then its value is not added to the received total
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Scope, identity and amount validation | AC-01–03 |
| Application | Fake observer and incomplete responses | AC-01–04 |
| Integration | Regtest two-invoice isolation, multi-output and Orchard fixtures | AC-01–04 |

## 10. Implementation Tasks

- [ ] Review the domain rules and resolve blocking questions.
- [ ] Write failing tests with synthetic observations and deterministic chain state.
- [ ] Implement the minimum behavior.
- [ ] Refactor; run tests, formatting and lint.
- [ ] Verify applicable real wallet and storage contracts before release.

## 11. Security & Privacy

Treat memo, label and external payloads as untrusted. Redact viewing keys, addresses and financial details in logs; quarantine conflicting ownership.

## 12. Dependencies

US-001, US-002, US-003, US-005. US-013 provides replay-safe processing. EP-04 implements the real observer.

## 13. Open Questions

Verify RPC fields for canonical receiver identity, Orchard output indexing, scope provenance and complete scan semantics. A trustworthy snapshot contract is required before production.

## 14. Definition of Done

- [ ] Acceptance criteria and applicable failure tests pass.
- [ ] Regtest integration evidence is recorded where required; production Orchard and recovery gaps are tracked.
- [ ] Formatting, lint and tests pass.
- [ ] Relevant ADRs, glossary and diagrams are reconciled.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-03](../epics/EP-03-payment-detection-settlement.md)
- [EP-02](../epics/EP-02-invoice-management.md)
- [Domain glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
