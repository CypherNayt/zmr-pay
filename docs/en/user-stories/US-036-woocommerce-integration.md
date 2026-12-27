---
id: US-036
epic: EP-09
title: Integrate WooCommerce
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# US-036 — Integrate WooCommerce

## 1. User Story

**As a** WooCommerce merchant,  
**I want** to offer Zecnero through a dedicated ZMR Pay payment gateway plugin,  
**So that** customers can pay supported ZMR-denominated orders from my WordPress shop.

## 2. Context

WooCommerce documents a Payment Gateway API and distinct checkout-block payment method integration, plus HPOS compatibility requirements. This plugin is a proposed community contribution, not an installed or published extension. US-035 defines the common order binding and security contract.

## 3. Scope

Proposed separate PHP WordPress/WooCommerce plugin (packaging/repository to be approved). Merchant-admin configuration for enabled network, HTTPS gateway origin, scoped API credentials and webhook signing key/provisioning instructions. Start with a tested WordPress/PHP/WooCommerce version matrix; support classic gateway flow using platform API and Checkout Blocks registration only after independent tests. Use WooCommerce order CRUD APIs and validate HPOS compatibility (do not assume direct posts/postmeta tables are authoritative). Declare only verified compatibility. The order total must be ZMR and losslessly representable at configured platform precision; plugin unavailable otherwise. No automatic fiat quotes.

At server-side payment selection validate owned order/cart, freeze amount, persist attempt/key, create/retrieve same invoice using US-035 and issue approved EP-08 checkout capability. Return safe checkout redirect only to configured origin, with no merchant API keys. If creation/grant uncertain, show pending/recovery guidance; do not retry new invoice due to page reload. Platform order is pending/on-hold according to tested lifecycle policy until current clean Paid and US-035 checks pass. Browser success return is display/refresh only, not payment proof. Signed webhook route verifies raw body and scoped bound invoice; durable inbox/intent and scheduled reconciliation cover duplicate, out-of-order and missing callback; apply platform payment completion through tested order APIs idempotently; audit previous paid and reorg correction in private admin note/review state without automatic refund or stock/shipment reversal. Test activation, deactivation and upgrade migrations; do not delete mappings/secrets irrecoverably, document protected backup/uninstall policy and disable payment choice when configuration unsupported.

## 4. Out of Scope

Fiat quote/conversion, direct card payments, multi-currency split payment, automatic refunds, wallet keys, unsupported Woo versions and unconditional compatibility claims.

## 5. Business Rules

- BR-01: Use common US-035 contract; validate server-side order authorization, native ZMR currency, exact amount and expected network.
- BR-02: Use supported gateway and order APIs; Classic and Blocks and HPOS tested separately. Do not declare compatibility before tests, and fail closed for unsupported version/config.
- BR-03: Persist attempt and binding independent of browser return/session; protect credential admin fields and webhook endpoint with server-side authorization/nonce for admin mutations, raw signature for callback.
- BR-04: Checkout redirects only to approved HTTPS ZMR Pay origin; no API credential or order PII in URL, no trust in return query parameters.
- BR-05: Pending orders remain unpaid until current clean Paid and checked policy; platform action uses durable idempotency/reconciliation. Corrected or exceptional payments reviewed without automatic cancellation/refund.
- BR-06: Plugin upgrade preserves mappings, inbox and action intent; disabled payment method stops new checkouts but preserves required reconciliation/alerts by documented operator process.

## 6. Domain Model

WooOrderAdapter, PaymentGateway registration, Blocks integration adapter, scoped OrderPaymentAttempt store and durable receiver/reconciliation job. Reuse shared fixtures; plugin must not reimplement payment-engine accounting.

### Invariants

- INV-01: A platform order cannot be marked paid from return URL alone.
- INV-02: Exact amount and scope match committed invoice; no lossy platform amount accepted.
- INV-03: No duplicate order completion intent across checkout retries and callbacks.

## 7. Acceptance Criteria

- [ ] AC-01: Supported test store installs/enables ZMR gateway only for losslessly supported ZMR order; classic/Blocks/HPOS support advertised only where tested.
- [ ] AC-02: Server creates one invoice binding and checkout grant for an owned order; concurrent/repeated payment selection resumes same intent.
- [ ] AC-03: Valid current clean Paid transitions order using tested platform API once per logical action; webhook duplicates, forged returns, stale or foreign invoices cannot mark paid.
- [ ] AC-04: Late, expired, overpaid or reorg cases surface admin review and preserve accounting/fulfillment history; reconciliation handles missing webhook.
- [ ] AC-05: Credential handling, admin permissions, upgrade/restart and compatibility matrix pass tests; no private key, raw payment secret or customer PII in gateway requests/logs.

## 8. BDD Scenarios

```gherkin
Feature: WooCommerce integration

  Scenario: Enable supported method (AC-01)
    Given a tested WooCommerce configuration with native ZMR precision
    When a customer opens a supported checkout mode
    Then ZMR Pay appears as an available payment option
    Given the order is in an unsupported currency
    Then ZMR Pay is unavailable

  Scenario: One order attempt (AC-02)
    Given an owned valid order with a reserved creation key
    When checkout is submitted twice or the response is lost
    Then the plugin binds one committed invoice and resumes its checkout grant

  Scenario: Current clean Paid and duplicate callback (AC-03)
    Given a bound order and verified current clean Paid invoice matching terms
    When signed events are duplicated
    Then one logical payment completion intent is applied through the order API
    Given a customer returns with only a Paid URL parameter
    Then no payment action is applied

  Scenario: Reorg or missing callback (AC-04)
    Given a previously paid order has a corrective invoice update
    When reconciliation reads the corrected state
    Then the merchant is alerted for review
    And no shipment or refund is automatically reversed

  Scenario: Upgrade and restricted administration (AC-05)
    Given a store with persisted bindings/inbox records
    When the plugin is upgraded
    Then records remain recoverable
    And unauthorized users cannot change the gateway credentials or scope
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Currency/precision, common mapping and error cases | AC-01–04 |
| Platform integration | Classic, Blocks, HPOS, authorized order and admin paths | AC-01–05 |
| E2E | Test shop + mocked/Regtest gateway, checkout retries and callback events | AC-02–04 |
| Security/release | Secrets, migration, compatibility matrix and install/uninstall | AC-01, AC-05 |

## 10. Implementation Tasks

- [ ] Community contributor selects target versions and reviews Woo API/Blocks/HPOS documentation.
- [ ] Start with shared fixtures and integration tests using synthetic ZMR orders.
- [ ] Implement gateway, secure settings, order binding, verified receiver and reconciliation.
- [ ] Test compatibility and migrations before declaring support; document limitations, install and recovery.

## 11. Security & Privacy

Use admin capability checks and CSRF protection for settings, safe output encoding, restricted outbound HTTPS host, raw signed webhook verification; secrets server-only. Follow WordPress/WooCommerce security conventions confirmed for supported versions. Do not send customer billing or shipping details to gateway.

## 12. Dependencies

US-035, US-019–026, US-031–034 and EP-10. Candidate shared PHP implementation or fixtures with PrestaShop; no Rust/TS SDK runtime dependency.

## 13. Open Questions

Choose WordPress/PHP/WooCommerce supported versions, native ZMR precision viability, pending/on-hold mapping and HPOS/Blocks testing, plugin repository/license compatibility and maintainers. If platform cannot represent ZMR safely, defer release.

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
- [WooCommerce Payment Gateway API](https://developer.woocommerce.com/docs/features/payments/payment-gateway-api/)
- [Checkout Blocks integration](https://developer.woocommerce.com/docs/block-development/extensible-blocks/cart-and-checkout-blocks/checkout-payment-methods/payment-method-integration/)
- [HPOS extension recipe book](https://developer.woocommerce.com/docs/features/orders/high-performance-order-storage/recipe-book/)
