---
id: US-035
epic: EP-09
title: Define a Shared Merchant Integration Contract
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# US-035 — Define a Shared Merchant Integration Contract

## 1. User Story

**As a** merchant integrator,  
**I want** to bind my order system to ZMR Pay through a versioned shared contract,  
**So that** all plugins and SDKs follow the same safe payment and reconciliation rules.

## 2. Context

EP-05 defines authenticated invoice creation/retrieval, EP-06 defines signed delivery and receiver idempotency, and EP-08 proposes a scoped customer checkout grant. Merchant order readiness is separate from payment settlement. Integration logic must not duplicate the wallet or consensus rules.

## 3. Scope

Define a reference adapter workflow, language-neutral fixtures and compatibility guide. Proposed order binding: integration instance/store scope + immutable platform order/payment-attempt ID + merchant/network + exact expected ZMR zatoshis + expires_at + persistent creation idempotency key + committed invoice_id after reconciliation. Freeze financial terms from trusted server-side order snapshot, not price supplied by buyer or browser. Initial connector profile accepts a store/order explicitly denominated in ZMR only, and only if supported platform version round-trips the amount at its declared precision; never relabel fiat as ZMR. Fiat quotes/rates, rounding/FX and mixed currency require separate approved future contract. Reject unsupported currency/precision rather than silently round.

Server workflow: reserve local payment attempt and immutable request; call authenticated POST using same merchant-scoped key across timeout/restart; reconcile ambiguous outcomes; persist committed invoice_id; issue scoped EP-08 checkout grant via reviewed new contract (not existing EP-05 route, grant only in approved checkout fragment; no credential in query/path, order metadata or logs); direct shopper only to trusted configured checkout origin and verify return against owned order. A lost grant response uses reviewed rotate/reissue flow for same invoice, never new invoice automatically. Allow a new payment attempt only under explicit merchant policy after prior attempt reconciliation; preserve old invoice mapping and alert possible late or double payments. Do not assign multiple active invoices silently.

Webhook handler verifies raw signature/time/key and scope before processing, validates schema and amount/network/known invoice, stores durable inbox/event sequence/intent, acknowledges 2xx after commit, handles duplicates and ordering, and retrieves current owner-scoped invoice via GET asynchronously. For shipment or paid-order transition, require coherent current Paid, expected amount matches frozen order, confirmed >= expected, Open and no unresolved review/reorg/late/unknown/overpayment condition under approved policy. Use stable order-action idempotency key and transactional outbox or validated recovery with platform; exactly-once external effects are not guaranteed. Default manual review for overpayment/expired/late/unknown/corrected or changed cart. Never auto-refund or undo shipped items, do not mark payment from browser return, signature alone or stale Paid. Maintain reconciliation job for lost/failed callbacks even after original invoice expires. Disable method for unsupported configurations. Versioned fixtures must cover all these outcomes, lifecycle and security.

## 4. Out of Scope

Fiat conversion/quote service, stock/fulfillment implementation, automatic refunds, custody, direct wallet RPC, custom checkout protocol, universal support for all shop platforms.

## 5. Business Rules

- BR-01: Only server-side authenticated, merchant/network-scoped connectors; store/API/webhook secrets separate and protected. Verify configured gateway/checkout origins and no automatic redirect forwarding credentials.
- BR-02: Persist a stable order-attempt reservation and original normalized amount/expiry/idempotency key before creation. On ambiguous result reconcile same key; do not generate second invoice silently.
- BR-03: Require explicit native ZMR currency and lossless platform amount conversion; if precision, currency, rounding or order terms unsupported, decline or review before funds are requested.
- BR-04: Verify signed webhook raw bytes and merchant/invoice scope, deduplicate event ID and compare numeric per-invoice sequence per US-026; keep receiver inbox/action intent durable, no direct effects from unsigned returns.
- BR-05: Use fresh authorized GET and approved policy before order paid/fulfillment. Reorg, stale, late/unknown, expired, overpaid or mismatched order are review cases; existing fulfillment is not automatically undone.
- BR-06: Independent adapters share test fixtures, mapping contract and compatibility matrix. Unsupported versions fail closed; release stable integration only after tested payment, crash/retry, recovery and security workflows.

## 6. Domain Model

Proposed OrderPaymentAttempt, StoreOrderBinding, frozen OrderTerms, PaymentGatewayClient, WebhookInbox, ReconciliationWorker and OrderActionIntent. Merchant side owns order state and platform lifecycle; ZMR Pay remains authoritative for invoice accounting.

### Invariants

- INV-01: One intentional order attempt maps to at most one committed invoice identity.
- INV-02: A browser return or historical event cannot authorize order payment.
- INV-03: No unsupported currency or lossy conversion can become an invoice request.

## 7. Acceptance Criteria

- [ ] AC-01: Trusted ZMR order creates and persists one exact invoice binding and scoped checkout link; duplicate or lost response recovers same binding.
- [ ] AC-02: Unsupported currency, precision, changed order or inconsistent expected amount/network never silently creates or settles order.
- [ ] AC-03: Verified duplicate/out-of-order callbacks and missing callbacks reconcile reliably; no duplicated order action or false paid on forged return.
- [ ] AC-04: Fresh clean Paid may produce one recoverable platform payment intent; late, stale, overpaid, expired or corrective states route to merchant review.
- [ ] AC-05: Shared versioned fixtures and compatibility/security requirements can be run by each connector; no credentials or PII leaked.

## 8. BDD Scenarios

```gherkin
Feature: Shared merchant integration contract

  Scenario: Recover a lost invoice response (AC-01)
    Given a trusted ZMR order with a durable creation reservation
    When invoice creation response is lost and the connector restarts
    Then it retries the original key and terms
    And binds the original committed invoice only

  Scenario Outline: Reject unsupported financial terms (AC-02)
    Given an order has <problem>
    When integration validates terms
    Then it does not silently request or credit payment
    Examples:
      | problem |
      | fiat currency without an approved quote contract |
      | platform precision cannot round-trip amount |
      | expected amount or network mismatches binding |
      | changed order total |

  Scenario: Duplicate and missing callbacks (AC-03)
    Given a valid invoice event is durably accepted
    When the callback repeats or a later notification is lost
    Then duplicate receipt creates no second action
    And scheduled reconciliation obtains the owned current state

  Scenario: Browser return is not settlement (AC-03)
    Given a customer returns to the shop with a forged Paid query parameter
    When the return handler executes
    Then no payment transition occurs without verified backend evidence

  Scenario Outline: Payment decision (AC-04)
    Given the current authenticated invoice view is <condition>
    When reconciliation evaluates merchant order readiness
    Then the decision is <result>
    Examples:
      | condition | result |
      | Paid, Open, no review and terms match | eligible action intent |
      | expired Paid | review |
      | previously Paid but now stale | review |
      | overpayment or late/unknown timing | review |
      | reorganization correction after fulfillment | review without automatic reversal |

  Scenario: Shared fixture suite (AC-05)
    Given a connector declares supported platform and API versions
    When language-neutral positive and negative fixtures run
    Then expected mappings and security behavior are reproducible
    And fixture data contain no real credentials or customer identity
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Exact mapping, state and review decisions, error categories | AC-01–04 |
| Application | Binding persistence, inbox and action intent, lost callbacks | AC-01–04 |
| Contract | Versioned fixture suite shared by all adapters | AC-01–05 |
| Security/E2E | Auth, scope, checkout origin and controlled Regtest lifecycle | AC-01–05 |

## 10. Implementation Tasks

- [ ] Agree shared contract, order-attempt policy, review mapping, fixture schema and compatibility ADR.
- [ ] Write language-neutral golden fixtures and failure tests before connectors.
- [ ] Build reference reconciliation example with durable binding and inbox.
- [ ] Document unsupported fiat/precision and recovery choices; review with plugin contributors.

## 11. Security & Privacy

Restrict credentials to server, validate approved HTTPS origins, protect checkout grants, no raw order/customer data in logs or ZMR Pay event payload. Payment event authenticates message, not external fulfillment. Use scope checks, safe retry, CSRF/admin authorization and no untrusted URL.

## 12. Dependencies

US-004–014, US-019–026, US-031–034; EP-07 merchant configuration and EP-10 durable operation. Checkout grant issuance contract must exist before actual redirect.

## 13. Open Questions

Approve exact native ZMR platform pricing/precision profile, order attempt/replacement policy, grant issuance recovery, merchant-specific review and action idempotency, compatibility suite and release maintenance ownership.

## 14. Definition of Done

- [ ] All acceptance criteria and applicable failure scenarios pass.
- [ ] Relevant unit, application and integration and compatibility tests pass.
- [ ] Formatting, lint and CI pass.
- [ ] Security and privacy review is complete; deferred work is tracked.
- [ ] Integration contracts, ADRs and relevant diagrams are aligned.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-09](../epics/EP-09-ecosystem-integrations.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)
- [EP-05](../epics/EP-05-rest-api.md)
- [EP-06](../epics/EP-06-webhook-notifications.md)
- [EP-08](../epics/EP-08-customer-checkout.md)
