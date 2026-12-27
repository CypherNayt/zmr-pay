---
id: US-019
epic: EP-05
title: Create an Invoice via REST
status: proposed
priority: MVP
milestone: v0.3.0
language: en
source_version: 1
---

# US-019 — Create an Invoice via REST

## 1. User Story

**As an** integrator,  
**I want** to create an invoice through an authenticated HTTP request,  
**So that** my merchant application can request a payment once, even when requests are retried.

## 2. Context

US-004 owns invoice creation and idempotency; US-005 owns unique address allocation. The REST adapter converts transport data and invokes application ports, never bypassing those rules. The following wire contract is a proposal for the developer alpha.

## 3. Scope

POST /api/v1/invoices with application/json, Authorization: Bearer <merchant-api-key> and required Idempotency-Key. The request has exactly amount_zatoshis (positive decimal-digit string without a leading zero) and expires_at (UTC RFC 3339 timestamp ending Z, normalized to the supported precision). Network, confirmation threshold and merchant identity derive from trusted configuration/context, not the body. Return 201 Created with Location: /api/v1/invoices/{invoice_id} and the committed invoice view defined by US-020. A successful replay returns 200 with the same Location and invoice identity, using the current committed view, not a byte-for-byte response replay.

Example (illustrative, not a running endpoint):
```http
POST /api/v1/invoices HTTP/1.1
Authorization: Bearer <merchant-api-key>
Content-Type: application/json
Idempotency-Key: demo-order-001

{"amount_zatoshis":"500000000","expires_at":"2030-01-02T12:00:00Z"}
```

The example represents exactly 5 ZMR; assume a test clock earlier than expiry.

## 4. Out of Scope

Public checkout, fiat quotes, discounts, merchant-supplied addresses, spending, refunds, webhook delivery, invoice cancellation and modification.

## 5. Business Rules

- BR-01: Authenticate and authorize invoice creation before side effects; use merchant identity from the verified principal.
- BR-02: Reject malformed, oversized or unknown fields including merchant_id, network, payment_address and confirmation_threshold. Decode amount with checked integer arithmetic and enforce EP-01 bounds. Reject zero, fractional notation, leading zeros and overflow.
- BR-03: Idempotency-Key is required, treated as opaque, bounded to 128 visible ASCII characters (no whitespace); compare normalized immutable terms in merchant scope. A replay of an already committed matching request works even after the original expiry. Apply future-expiry checks only to new creation.
- BR-04: Reserve key and creation intent durably before wallet allocation. Concurrent identical requests converge on one invoice; conflicting terms return 409. Unknown allocation or persistence outcome is reconciled; do not retry allocation blindly or claim success until commit.
- BR-05: New committed creation returns 201; matching committed replay returns 200 with same invoice ID/address. While a request is unresolved return a documented 409 creation_in_progress or 503 creation_outcome_unknown and instruct reuse of the same key. No partial invoice is returned.
- BR-06: Expiry is validated against a trusted server clock for new requests. Network and threshold are immutable invoice terms. Neither wallet or storage errors nor arbitrary upstream messages go directly to clients.

## 6. Domain Model

Proposed CreateInvoiceRequest DTO and InvoiceResponse DTO at the HTTP boundary; CreateInvoice application use case; MonetaryAmount, InvoiceId, MerchantId, Network, PaymentAddress, ConfirmationPolicy, Clock, AddressProvider, InvoiceRepository and merchant-scoped creation reservation.

### Invariants

- INV-01: Only committed invoices have successful HTTP responses.
- INV-02: One creation intent has at most one visible invoice and assigned receiving address.
- INV-03: HTTP adapter does not implement independent money or address allocation rules.

## 7. Acceptance Criteria

- [ ] AC-01: Authorized valid creation returns 201, Location, exact atomic amount, immutable terms and Pending settlement.
- [ ] AC-02: Malformed or invalid input and missing key are rejected before side effects.
- [ ] AC-03: A matching replay after response loss, including after expiry, returns 200 with the same ID/address; concurrent matching requests do not create duplicates.
- [ ] AC-04: Reusing a key with different terms returns 409; the same key in another merchant scope does not expose or reuse the original invoice.
- [ ] AC-05: Allocation/persistence outage or ambiguous outcome returns a safe documented error, preserves recoverable intent and never exposes a partially committed invoice.

## 8. BDD Scenarios

```gherkin
Feature: Create an invoice via REST

  Scenario: Create a committed invoice (AC-01)
    Given a valid merchant credential with invoices:write
    And a trusted clock before the requested expiry
    When POST /api/v1/invoices requests "500000000" zatoshis with a new key
    Then status is 201 and Location identifies the committed invoice
    And expected_amount_zatoshis is "500000000"
    And settlement is Pending

  Scenario Outline: Reject invalid requests (AC-02)
    Given an authenticated integrator sends <input>
    When creation is attempted
    Then the API returns the documented client error
    And no address is allocated
    Examples:
      | input |
      | malformed JSON |
      | numeric amount instead of a string |
      | zero, fractional or overflowing amount |
      | unknown merchant_id field |
      | no idempotency key |
      | expiry in the past for a new key |

  Scenario: Lost response and expired retry (AC-03)
    Given the invoice was committed but the client lost the response
    And its expiry has since passed
    When the owner repeats the same normalized request and key
    Then status is 200 with the original invoice and address
    And no additional address is allocated

  Scenario: Parallel matching requests (AC-03)
    Given two valid concurrent requests share a merchant, key and terms
    When the requests complete or are retried using the same key
    Then both successful responses identify the same invoice

  Scenario: Conflicting or separately scoped keys (AC-04)
    Given merchant A created an invoice using key K
    When A reuses K with different terms
    Then status is 409
    When merchant B uses K with valid terms
    Then B may create its own distinct invoice

  Scenario: Unknown allocation result (AC-05)
    Given an allocated address response was lost
    When creation is interrupted and retried with the same key
    Then no success is reported until reconciliation and commit
    And the reservation prevents unverified repeat allocation
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | DTO validation, normalization, checked conversion, response mapping | AC-01–02 |
| Application | Fake address provider; replay, conflicting terms, failure injection | AC-03–05 |
| HTTP integration | Headers, status codes, concurrency and merchant scoping | AC-01–05 |
| End-to-end | Wallet + durable store; interrupt allocation and repeat key | AC-03, AC-05 |

## 10. Implementation Tasks

- [ ] Agree on wire fields and limits in an ADR.
- [ ] Write failing HTTP and application tests first; implement typed DTOs and call US-004.
- [ ] Test durable reservation and concurrency with real store and wallet adapters.
- [ ] Refactor and align OpenAPI examples, error codes, and CI.

## 11. Security & Privacy

Never log Bearer credentials, idempotency values, receiving addresses or raw request bodies by default. Bind identity to authentication; reject mass assignment; enforce request size/time limits. No spending capability is exposed.

## 12. Dependencies

US-001, US-002, US-004, US-005, US-007, US-015, US-016, US-021 and US-022. EP-10 durable storage/reservations needed before production.

## 13. Open Questions

Approve timestamp precision, maximum expiry, amount bounds, idempotency retention and normalized comparison. Preserve unresolved intents until reconciled; define retention/tombstone policy before release. Framework choice remains open.

## 14. Definition of Done

- [ ] All acceptance criteria and applicable failure scenarios pass.
- [ ] Relevant unit, application and HTTP integration tests pass.
- [ ] Formatting, lint and CI pass.
- [ ] Security and privacy review is complete; deferred work is tracked.
- [ ] OpenAPI contract, ADRs and relevant diagrams are aligned.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-05](../epics/EP-05-rest-api.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)
- [US-004](US-004-create-invoice.md)
- [US-005](US-005-unique-payment-address.md)
