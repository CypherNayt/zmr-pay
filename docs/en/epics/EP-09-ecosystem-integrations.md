---
id: EP-09
title: Ecosystem Integrations
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# EP-09 — Ecosystem Integrations

## 1. Context

ZMR Pay’s roadmap reserves ecosystem integrations for post-MVP v1.x. The core public merchant REST, signed webhooks and hosted checkout contracts are proposed in EP-05/06/08. External shops and application developers need shared semantics, tested adapters and explicit compatibility, not separate payment engines.

## 2. Objective

Create a common integration contract and contribution tracks for WooCommerce, PrestaShop, Rust SDK, JavaScript/TypeScript SDK and an exploratory ZecMail interoperability spike, all retaining merchant custody and authoritative backend payment rules.

## 3. Business Value

Merchants can accept ZMR in supported shops with fewer custom steps. Developers can integrate through language-native libraries and tested examples; independent community contributors can own platform-specific packages without duplicating settlement and security policies.

## 4. Scope

- [ ] Shared merchant order binding, reconciliation and fixture contract
- [ ] WooCommerce plugin contribution
- [ ] PrestaShop module contribution
- [ ] Rust SDK contribution
- [ ] Server-side JavaScript/TypeScript SDK contribution
- [ ] ZecMail feasibility spike (not native integration commitment)

## 5. Out of Scope

Automatic fiat conversion/FX quote, custody, automatic refunds, direct wallet/node APIs, new blockchain consensus, generic plugin marketplace, guaranteed external fulfillment, broad version compatibility or publication/maintainer agreement without review.

## 6. Business Rules

| ID | Rule |
|---|---|
| BR-EP-09-001 | Public reviewed contracts only; no direct wallet access, custody or internal implementation coupling. |
| BR-EP-09-002 | Freeze exact trusted ZMR order terms and maintain stable merchant-scoped attempt/idempotency binding. No silent currency conversion or rounding. |
| BR-EP-09-003 | Signed callback is historical; deduplicate and reconcile current owned invoice before order action, with explicit exception review. |
| BR-EP-09-004 | API credentials and signing keys remain server-side; checkout capability scoped; no private customer/order metadata forwarded by default. |
| BR-EP-09-005 | Use documented platform APIs and proven compatibility/precision matrix; unsupported versions/currencies disabled. |
| BR-EP-09-006 | Shared fixtures, versioning, security reviews and package ownership precede release; external native integrations only with maintainers' agreement. |
| BR-EP-09-007 | No checkout bearer grant or sensitive order metadata written to blockchain memos/community posts; ZecMail track is feasibility only. |

## 7. Domain Concepts

Proposed OrderPaymentAttempt, StoreOrderBinding, MerchantIntegrationPolicy, WebhookInbox, OrderActionIntent, ReconciliationWorker and SDK public DTOs. Plugins and SDKs operate across a public protocol boundary. ZMR Pay owns invoice lifecycle and payment observation; external platforms own order/fulfillment; customers retain their wallets. Use one stable idempotency key per deliberate order attempt; persist binding; replay signed events safely; current GET verifies fresh settlement; exceptional payment goes to merchant review. Native-ZMR-only connector scope initially; arbitrary fiat pricing requires separate quote/rounding contract. Prove platform exactness; platform precision restrictions can narrow supported orders or block release.

| Track | Proposed implementation | Status |
|---|---|---|
| WooCommerce | PHP gateway plugin; Classic/Blocks/HPOS matrix | Proposed |
| PrestaShop | PHP payment module; cart/order/precision matrix | Proposed |
| Rust SDK | Typed transport, checked amounts, webhook verifier | Proposed |
| JS/TS SDK | Server-only client, runtime codec, raw-body verifier | Proposed |
| ZecMail | Privacy/compatibility feasibility and maintainer discussion | Spike proposed |

Suggested sequence: US-035 contract and fixtures first; US-036–039 can proceed independently once APIs are stable and ownership assigned; US-040 research may begin independently but no native implementation implied. Repositories, package names, platform runtime versions, licensing and release owners are open decisions.

## 8. User Stories

| ID | Title | Priority | Status |
|---|---|---|---|
| [US-035](../user-stories/US-035-merchant-integration-contract.md) | Define a Shared Merchant Integration Contract | post-MVP | proposed |
| [US-036](../user-stories/US-036-woocommerce-integration.md) | Integrate WooCommerce | post-MVP | proposed |
| [US-037](../user-stories/US-037-prestashop-integration.md) | Integrate PrestaShop | post-MVP | proposed |
| [US-038](../user-stories/US-038-rust-sdk.md) | Publish a Rust SDK | post-MVP | proposed |
| [US-039](../user-stories/US-039-typescript-sdk.md) | Publish a JavaScript and TypeScript SDK | post-MVP | proposed |
| [US-040](../user-stories/US-040-zecmail-integration-spike.md) | Explore ZecMail Integration | post-MVP | proposed |

## 9. Dependencies

| Epic | Reason | Blocking? |
|---|---|---|
| [EP-01](EP-01-domain-foundations.md) | Atomic amount/address semantics | Yes |
| [EP-02](EP-02-invoice-management.md) | Stable invoice binding and expiry | Yes |
| [EP-03](EP-03-payment-detection-settlement.md) | Corrective settlement and review | Yes |
| [EP-04](EP-04-wallet-integration.md) | Verified production wallet/Orchard | Yes before production |
| [EP-05](EP-05-rest-api.md) | Versioned authenticated requests and errors | Yes |
| [EP-06](EP-06-webhook-notifications.md) | Signature, retries, dedup and ordering | Yes |
| [EP-08](EP-08-customer-checkout.md) | Scoped hosted checkout capability, privileged grant issuance contract | Yes for hosted plugins |
| [EP-07](EP-07-merchant-dashboard.md) | Merchant configuration/link sharing | Collaboration |
| EP-10 | Durable operation, TLS, security, recovery | Before production exposure |
| EP-11 | Translatable connector UX | Cross-cutting |

External release gating includes tested platform/SDK matrix and independently approved scope; ZecMail native work additionally requires cooperation and safe sharing channel.

## 10. Security and Privacy

API keys and signing secrets server-only and scoped; protect app settings, validate order ownership and exact frozen terms, verify raw webhook and durable dedup, avoid customer PII transmission, use approved checkout origins and no credential forwarding on redirects. No spending keys or direct wallet access. Reject stale/historical or review-needed payment as automatic completion. No on-chain bearer grant/identity metadata.

## 11. Risks and Open Questions

| Risk | Impact | Mitigation or decision |
|---|---|---|
| Duplicate creation or callback | Extra invoice / repeated order effects | Durable attempt/key, inbox and idempotent intent |
| Fiat or lossy platform precision | Incorrect exact invoice | Native ZMR first; prove exactness, fail closed |
| Stale/reorg Paid or browser forged return | Wrong fulfillment | Authenticated fresh GET and exception review |
| Platform/version mismatch | Broken checkout/order state | Tested official API matrix and feature gating |
| SDK unsafe Number/unknown enum | Precision/state error | Canonical strings, runtime validation, checked conversion |
| Secret or capability leakage | Unauthorized read/action | Scoped protected storage, no browser keys or chain memo tokens |
| Package ownership/licensing | Maintenance or publication conflict | Review namespace, license, maintainers before release |
| No safe ZecMail interface/channel | Integration infeasible | Spike, upstream review and defer if unsafe |

## 12. Acceptance Criteria

- [ ] Shared order integration contract and versioned fixtures reviewed.
- [ ] Each connector that ships passes exact platform precision, order binding, current settlement, duplicate/reorg/recovery and security checks.
- [ ] Rust and JS/TS SDKs match reviewed protocol and signature fixture versions, documented compatibility and package review.
- [ ] Hosted checkout uses approved EP-08 grant contract; no merchant credentials/browser return as settlement.
- [ ] ZecMail feasibility report records actual findings, safety limits and upstream dependency; no required native integration if blocked.
- [ ] Deferred tracks and unsupported versions/currencies explicitly documented.

## 13. Definition of Done

- [ ] Six stories reviewed; feasible implementation tracks completed or explicitly deferred with reason and maintainer ownership.
- [ ] Shared fixture and compatibility suites pass for released connectors/SDKs.
- [ ] Security, license, dependency, packaging and production readiness reviewed before publishing.
- [ ] Actual Orchard, reorg/restart and EP-10 gates satisfied for production use.
- [ ] ADRs, diagrams, install/recovery guide, limitations and contribution ownership updated.
- [ ] Required CI and code reviews pass; no upstream integration or package claim without verified release.

## 14. Diagrams

![Proposed ecosystem integration architecture](../../assets/diagrams/architecture/ecosystem-integrations.svg)

[Editable Excalidraw source](../../assets/diagrams/architecture/ecosystem-integrations.excalidraw)

Independent plugins and SDK clients share a reviewed merchant protocol. Hosted checkout serves customer view and customer pays from own wallet; ZecMail feasibility is distinct and uncommitted.

## 15. References

- [Roadmap](../ROADMAP.md)
- [Glossary](../GLOSSARY.md)
- [EP-05](EP-05-rest-api.md)
- [EP-06](EP-06-webhook-notifications.md)
- [EP-08](EP-08-customer-checkout.md)
- [WooCommerce Payment Gateway API](https://developer.woocommerce.com/docs/features/payments/payment-gateway-api/)
- [WooCommerce Blocks payment method integration](https://developer.woocommerce.com/docs/block-development/extensible-blocks/cart-and-checkout-blocks/checkout-payment-methods/payment-method-integration/)
- [PrestaShop payment module docs](https://devdocs.prestashop-project.org/9/modules/payment/)
- [Zecnero ecosystem listing](https://zecnero.org/ecosystem)
