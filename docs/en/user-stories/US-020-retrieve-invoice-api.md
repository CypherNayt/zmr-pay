---
id: US-020
epic: EP-05
title: Retrieve Invoice Status via REST
status: proposed
priority: MVP
milestone: v0.3.0
language: en
source_version: 1
---

# US-020 — Retrieve Invoice Status via REST

## 1. User Story

**As an** integrator,  
**I want** to retrieve an owned invoice and its latest known settlement snapshot,  
**So that** my application can display payment progress without mistaking stale observations for current payment evidence.

## 2. Context

US-006 defines scoped read-only retrieval; EP-03 owns exact settlement and corrective transitions. Reading the API must not trigger a synchronous blockchain scan or allocate an address.

## 3. Scope

GET /api/v1/invoices/{invoice_id} with a verified invoices:read credential. Return 200 with a coherent committed view, Cache-Control: no-store; 404 with the same safe error for missing and out-of-scope invoices. Proposed shared view (US-019 also returns this shape):

| Field | Wire representation / rule |
|---|---|
| invoice_id | opaque string, never interpreted by integrators |
| network | configured network identifier |
| payment_address | validated address allocated by merchant wallet |
| expected_amount_zatoshis | canonical decimal string, positive |
| received_amount_zatoshis / confirmed_amount_zatoshis | canonical non-negative strings from one snapshot |
| created_at / expires_at | UTC RFC 3339 timestamps |
| confirmation_threshold | positive integer fixed for invoice |
| settlement | Pending, PartiallyPaid, Confirming, Paid |
| expiration | Open or Expired, independent of settlement |
| observation.status | current, stale or unavailable |
| observation.as_of / observation.scanned_height | timestamp and nonnegative height or null if no snapshot |
| revision | opaque snapshot revision string; changes on committed reconciliation |
| excess_received_zatoshis / excess_confirmed_zatoshis | exact nonnegative strings derived from the same totals |
| timing | domain-derived late payment information; proposed on_time/late/mixed/unknown or no_deposits, review EP-03 mapping |

Illustrative response excerpt, not a complete response:
```json
{
  "expected_amount_zatoshis": "500000000",
  "received_amount_zatoshis": "500000000",
  "confirmed_amount_zatoshis": "0",
  "confirmation_threshold": 21,
  "settlement": "Confirming",
  "expiration": "Open",
  "observation": {"status":"current","as_of":"2030-01-01T12:00:00Z","scanned_height":105}
}
```
An unavailable observation can still return a committed historical view with HTTP 200; an unavailable repository returns 503. If no observation has ever been committed, initial zero totals are historical initial state, not evidence of no deposit.

## 4. Out of Scope

Public invoice lookup, listings, exports, transaction details, polling wallet RPC directly, finality guarantee, and checkout UI.

## 5. Business Rules

- BR-01: Scope every lookup to merchant context in the repository/use case. Missing and foreign IDs share the same 404 response envelope.
- BR-02: Serialize the existing domain snapshot without calculating a new settlement in the HTTP adapter. Read immutable terms, amounts, revision and settlement coherently.
- BR-03: Serialize all monetary values as canonical decimal strings; never use floating point. Confirmed <= received in each snapshot.
- BR-04: Expose observation freshness independently of settlement. If observer evidence is stale or unavailable, return the last committed snapshot with explicit historical status; do not imply absence of payment. Request time may advance expiration without changing stored immutable terms.
- BR-05: A reorg can reverse Paid to Confirming, PartiallyPaid or Pending. Reflect the latest committed revision and never monotonic-cache prior Paid as a guarantee.
- BR-06: Use no-store on invoice responses and error responses; ensure read requests do not allocate addresses or trigger wallet scans.

## 6. Domain Model

InvoiceView, SettlementSummary, SettlementStatus, expiration indicator, observation availability, snapshot revision and scope-aware InvoiceRepository. Proposed API DTOs map domain states explicitly.

### Invariants

- INV-01: No cross-merchant data exposure.
- INV-02: A response never mixes amounts from different revisions.
- INV-03: No fresh payment claim is derived from stale or missing chain evidence.

## 7. Acceptance Criteria

- [ ] AC-01: Return a complete coherent view with correct exact amounts, network, address, timestamps, threshold and settlement for an authorized owner.
- [ ] AC-02: Missing/foreign invoice returns indistinguishable 404; no data is disclosed.
- [ ] AC-03: Partial, confirming, Paid and overpaid observations map deterministically without conflating expiration or lateness with settlement.
- [ ] AC-04: When the observer is stale or unavailable, return historical snapshot with explicit freshness and no synchronous wallet call; repository outage returns 503.
- [ ] AC-05: After verified reorg, a subsequent retrieval reflects the corrected revision and reverted settlement.

## 8. BDD Scenarios

```gherkin
Feature: Retrieve invoice status via REST

  Scenario: Owned invoice (AC-01)
    Given merchant A owns a committed 5 ZMR invoice
    When A retrieves it with invoices:read
    Then status is 200 and monetary fields are decimal strings
    And all settlement fields belong to the same committed revision

  Scenario Outline: Hide resource existence (AC-02)
    Given the requested invoice is <kind>
    When an authorized merchant retrieves it
    Then status is 404 with the same problem type
    Examples:
      | kind |
      | missing |
      | owned by a different merchant |

  Scenario: Independent settlement and expiry (AC-03)
    Given a 5 ZMR expired invoice has 6 ZMR received and 3 ZMR confirmed
    When its owner retrieves it
    Then settlement is Confirming and expiration is Expired
    And excess_received_zatoshis is "100000000"
    And excess_confirmed_zatoshis is "0"

  Scenario: Historical Paid when unavailable (AC-04)
    Given the last committed view was Paid
    And wallet observation is unavailable
    When the owner retrieves the invoice
    Then status is 200 with historical Paid and observation.status unavailable
    And no new wallet scan is initiated

  Scenario: Store outage (AC-04)
    Given the repository cannot return a committed view
    When an authorized owner retrieves the invoice
    Then status is 503 without fabricated totals

  Scenario: Reorg reverses Paid (AC-05)
    Given an invoice previously had a verified Paid revision
    And reconciliation committed a new revision with insufficient confirmed funds
    When the owner retrieves the invoice again
    Then the latest revision and corrected settlement are returned
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | DTO enum and exact string mapping; independent indicators | AC-01, AC-03–05 |
| Application | scoped read, coherent snapshot, freshness, reorg | AC-01–05 |
| HTTP integration | no-store, 404 equivalence, 503, read-only effects | AC-01–05 |
| End-to-end | Regtest payment observation and validated reorg scenario | AC-03–05 |

## 10. Implementation Tasks

- [ ] Agree on public view mapping including timing and observation metadata.
- [ ] Write read adapter contract and authorization tests.
- [ ] Implement transport mapping through US-006 without wallet RPC.
- [ ] Test stale/historical states and corrected revisions; align OpenAPI.

## 11. Security & Privacy

Invoice addresses and amounts remain merchant-sensitive even on a shielded chain. Use authenticated access only; no raw deposit memos, viewing keys, or upstream wallet details. Public checkout requires a separate scoped capability in EP-08.

## 12. Dependencies

US-006, US-008–US-014, US-017, US-021, US-022. EP-10 required for durable consistent reads.

## 13. Open Questions

Confirm public revision representation, freshness/as_of definitions, timing enum mapping to EP-03 and expiry clock semantics. Resolve stable field names before freezing v1.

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
- [US-006](US-006-get-invoice.md)
- [EP-03](../epics/EP-03-payment-detection-settlement.md)
