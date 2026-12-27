---
id: US-037
epic: EP-09
title: Integrate PrestaShop
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# US-037 — Integrate PrestaShop

## 1. User Story

**As a** PrestaShop merchant,  
**I want** to offer ZMR Pay as a hosted payment module,  
**So that** customers of my supported shop can pay ZMR orders with their own wallet.

## 2. Context

PrestaShop documents payment modules, payment options and security rules including validating cart ownership and source of payment callbacks. The platform may expose monetary operations through float-based interfaces; compatibility with all eight ZMR decimal places is not assumed. US-035 requires proven lossless representation.

## 3. Scope

Proposed independent PHP PrestaShop payment module using reviewed PaymentModule/PaymentOption and appropriate controller hooks for chosen tested release(s); official docs for PrestaShop 9 are a starting point, not a compatibility guarantee. Hosted checkout option, secure merchant-admin settings, server-side cart ownership and exact totals, persistent scoped order/cart/payment-attempt mapping, gateway invoice and grant issuance through approved contracts. Freeze immutable order terms and handle cart changes before payment; choose supported platform lifecycle for pending order vs order creation on verified payment, including stock and multi-order carts. Initially support only native ZMR with exact values demonstrably representable through the target platform flow; restrict allowed precision/amount range or disable if exact round-trip impossible. Never convert fiat or silently round to default currency. Exclude multi-order/multi-shop cases until explicit tests; if support is added, scope each shop/cart/order and avoid ambiguous binding.

Verify authorized cart/customer session before redirect; persist idempotency and mapping in module data store, use safe checkout capability and trusted origin. Browser return no payment proof. Verified signed webhook and authenticated reconciliation enforce US-035, then platform action only through tested supported order/status path. Validate incoming invoice amount/denomination and compare frozen cart before calling order validation or paid transition; if required PHP/platform interface loses precision or semantics cannot be proven, fail closed/manual review, never blindly use Cart total or float conversion. For verified exception states preserve order history and notify merchant, no refund or stock reversal. Test module lifecycle/upgrade, permissions and safe disable/recovery.

## 4. Out of Scope

Fiat conversion, public checkout replacement, arbitrary PrestaShop version guarantees, multicurrency/multi-shop/multi-order unless approved separately, automated refund and direct wallet access.

## 5. Business Rules

- BR-01: Common integration contract and server-side cart/order ownership, authenticated scope and unique binding. No untrusted cart ID or amount accepted.
- BR-02: Use approved platform hooks and order creation/status semantics for chosen version; test order existence and stock behavior. No duplicate validateOrder or paid transition on retries.
- BR-03: Only losslessly representable native ZMR order totals; prove end-to-end precision at actual platform persistence/API boundaries, and reject mismatches or changed cart terms.
- BR-04: Use secure hosted redirect and verified callback/inbox; payment confirmation requires current clean scoped invoice and approved policy, not customer return or event alone.
- BR-05: Late/expired/overpaid/stale or corrective cases use review state without automatic refunds/fulfillment reversals. Reconcile failed callbacks on durable schedule.
- BR-06: Module settings protected by platform authorization and CSRF, secret storage and logs protected, explicit version and uninstall/migration policy.

## 6. Domain Model

PrestaShopPaymentModuleAdapter, cart/order attempt mapping, scoped invoice binding, webhook controller/inbox, reconciliation and status transition intent. Platform owns physical order workflow.

### Invariants

- INV-01: No unauthorized cart validation.
- INV-02: No float rounding is accepted as exact ZMR settlement evidence.
- INV-03: Retry or reorg cannot silently create duplicate order or automatic refund.

## 7. Acceptance Criteria

- [ ] AC-01: Supported version/store provides enabled option only for approved ZMR denomination and precision; unsupported carts/currencies/versions rejected.
- [ ] AC-02: Owned cart attempt is bound to one committed invoice and grant; lost response/repeated customer return does not create duplicates.
- [ ] AC-03: Valid current clean Paid with exact frozen terms triggers one logical platform order/payment action; forged callback/return, invalid cart, mismatched amount and foreign invoice rejected.
- [ ] AC-04: Missing/duplicate/reordered webhook and reorg/expiry/overpayment cases reconcile or enter review; no automatic reversal of fulfillment.
- [ ] AC-05: Module installation, upgrade and disable preserve recoverable state and scoped secret/admin controls; tested version/precision matrix documented.

## 8. BDD Scenarios

```gherkin
Feature: PrestaShop integration

  Scenario: Supported native ZMR checkout (AC-01)
    Given a tested shop configuration with exact supported ZMR amounts
    When an eligible customer selects payment options
    Then ZMR Pay is available
    Given a platform amount fails lossless precision tests
    Then the method is not enabled for that order

  Scenario: Authorized cart creation retry (AC-02)
    Given an owned cart and durable payment attempt
    When an invoice creation response is lost
    Then reconciliation reuses the original key
    And only one invoice binding is committed

  Scenario: Reject invalid cart or terms (AC-03)
    Given a callback or return references a cart not owned by the correct scope
    Or the invoice amount differs from frozen order terms
    When order validation is requested
    Then no order payment action is applied

  Scenario: Verified settlement (AC-03)
    Given the bound invoice is verified current clean Paid with matching exact terms
    When the module reconciles twice
    Then at most one logical platform payment action is applied

  Scenario: Corrective update (AC-04)
    Given a previously paid order receives verified reorganization correction
    When the module reconciles its current invoice
    Then the merchant sees review guidance
    And no automatic refund or shipment reversal is triggered

  Scenario: Recoverable module lifecycle (AC-05)
    Given durable cart/order bindings and protected configuration
    When the module upgrades or is disabled
    Then existing mappings remain recoverable under documented policy
    And unauthorized administration cannot access credentials
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Exact currency/amount checks, ownership and state mapping | AC-01–04 |
| Platform integration | Payment option, cart/order lifecycle, admin rights, supported version | AC-01–05 |
| E2E | Test shop with mock/Regtest gateway, retry and reorg outcomes | AC-02–04 |
| Security/release | Signed callback, precision matrix, migration and restricted settings | AC-01, AC-05 |

## 10. Implementation Tasks

- [ ] Community contributor selects tested version, documented payment option/controller and order lifecycle.
- [ ] Establish native ZMR precision feasibility with real platform persistence before implementation.
- [ ] Write shared fixture and cart ownership tests; implement secure module and reconciliation.
- [ ] Test installation/upgrade/disable and declare only verified compatibility.

## 11. Security & Privacy

Use dedicated scoped credentials server-side, validate cart ownership and callback raw signature; never trust incoming cart/customer ID or price. Do not transmit customer data to ZMR Pay. Protect module settings; no arbitrary callback destinations or redirects.

## 12. Dependencies

US-035, US-019–026, US-031–034, EP-10; US-036 may share PHP fixtures but not platform-specific APIs.

## 13. Open Questions

Approve supported PrestaShop/PHP versions, exact native ZMR precision limitations, cart/order and stock lifecycle, multi-shop exclusions, compatibility/licensing and maintainer. If no safe amount path, retain as feasibility work.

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
- [PrestaShop payment module documentation](https://devdocs.prestashop-project.org/9/modules/payment/)
- [PrestaShop PaymentModule source (development branch; verify supported release)](https://github.com/PrestaShop/PrestaShop/blob/develop/classes/PaymentModule.php)
