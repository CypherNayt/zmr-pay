---
id: EP-08
title: Customer Checkout
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# EP-08 — Customer Checkout

## 1. Context

ZMR Pay has proposed invoice/payment domain, wallet observation, REST API, webhook and merchant dashboard contracts. The roadmap places customer checkout in post-MVP v1.x. A customer-facing view must narrowly authorize reading one payment request and allow the customer to pay using their own wallet.

## 2. Objective

Provide a simple, accessible and privacy-conscious checkout with scoped link, validated payment instructions, exact amount, deadline, confirmation tracking and safe exception guidance. Keep payment settlement authoritative in backend and spending outside ZMR Pay.

## 3. Business Value

Merchants can share one payment request without exposing dashboard/merchant API; customers can verify amount and network, use their wallet, follow confirmation progress and understand when merchant review is needed.

## 4. Scope

- [ ] Scoped customer checkout grant and read-only session
- [ ] Validated address, exact amount, address-only QR and copy fallback
- [ ] Advisory deadline and bounded status refresh
- [ ] Completion, partial/overpayment, expiry, stale observation and corrective review guidance

## 5. Out of Scope

Custodial or automatic send, wallet key requests, customer account/PII collection, fiat conversion, unsupported payment URI, automatic refund/renewal, merchant fulfillment guarantees, arbitrary redirects, public invoice listings or raw payment history.

## 6. Business Rules

| ID | Rule |
|---|---|
| BR-EP-08-001 | One scoped, revocable time-limited checkout grant authorizes only read access to one committed invoice. |
| BR-EP-08-002 | Only backend-validated committed receiver and exact amounts; Mainnet Orchard unified address; no mining address or unverified URI. |
| BR-EP-08-003 | QR encodes only validated address in first profile, enabled after wallet/decoder tests; manual copy alternative. |
| BR-EP-08-004 | Expiry, settlement, observation and review remain independent; countdown is advisory; no stale payment instructions. |
| BR-EP-08-005 | Verified Paid is policy-based and reversible; partial/overpayment/late/reorg guidance prevents automatic resend or refund. |
| BR-EP-08-006 | Private same-origin minimal read projection, no merchant credentials or third-party tracking, bounded polling and safe navigation. |

## 7. Domain Concepts

Proposed CheckoutGrant/CheckoutSession, CheckoutHandle, CheckoutView, CheckoutPaymentInstructions, CheckoutStatusView and CheckoutOutcomeView are scoped application/presentation projections, not alternate Invoice aggregates. Backend owns validated receiver, exact atomic amounts, expiry, settlement and review eligibility. Merchant grant creation/revocation is a new privileged contract; customer read/exchange is a new narrow interface, not EP-05 merchant invoice lookup.

| Page state | Meaning / guidance |
|---|---|
| Awaiting payment | current Pending, eligible payment instruction only; no claim that nothing was sent |
| Partial payment | current PartiallyPaid, missing received amount; check wallet for in-flight transfer |
| Confirming | current received >= expected but confirmed < expected; wait, no further payment prompt |
| Confirmed | current Paid under threshold, no review; no fulfillment or finality promise |
| Review required | expired/late/unknown timing, overpayment or corrective hold; merchant reconciles |
| Observation unavailable | stale/unavailable historical snapshot with as-of; no new settlement or payment prompt |
| Access unavailable | invalid/expired/revoked grant; neutral unavailable view |

The review-required overlay does not change domain settlement. An approved policy is required for post-reorg hold clearance and overpayment review. Public checkout is separate from merchant session and wallet. Accessibility target WCAG 2.2 AA, responsive layouts and no third-party analytics by default. QR mock is not scannable; no actual URI interoperability claimed.

## 8. User Stories

| ID | Title | Priority | Status |
|---|---|---|---|
| [US-031](../user-stories/US-031-open-customer-checkout.md) | Open a Scoped Customer Checkout | post-MVP | proposed |
| [US-032](../user-stories/US-032-display-payment-instructions.md) | Display Verified Payment Instructions | post-MVP | proposed |
| [US-033](../user-stories/US-033-track-checkout-payment-progress.md) | Track Payment Progress and Expiration | post-MVP | proposed |
| [US-034](../user-stories/US-034-checkout-payment-outcome.md) | Communicate Payment Completion and Exceptions | post-MVP | proposed |

## 9. Dependencies

| Epic | Reason | Blocking? |
|---|---|---|
| [EP-01](EP-01-domain-foundations.md) | Exact amounts and address validation | Yes |
| [EP-02](EP-02-invoice-management.md) | Immutable receiver/terms, expiry | Yes |
| [EP-03](EP-03-payment-detection-settlement.md) | Canonical totals, confirmations, review and correction | Yes |
| [EP-04](EP-04-wallet-integration.md) | Verified address/observation and Orchard validation | Yes for real payments |
| [EP-05](EP-05-rest-api.md) | Merchant authorization and shared schema; new checkout contract needed | Yes |
| [EP-06](EP-06-webhook-notifications.md) | Merchant receives independent corrective notifications | Yes for integrated merchant flow |
| [EP-07](EP-07-merchant-dashboard.md) | Merchant share workflow, UI patterns | Contract collaboration |
| EP-10 | Durable grants, TLS, rate limits, safe service deployment | Before exposure |
| EP-11 | translatable copy and RTL | Cross-cutting |

Agree checkout capability and minimal DTO first. Build against synthetic fixtures; validate actual wallet QR scanning, network address restrictions, Orchard and real recovery before production. No new public routes presumed implemented.

## 10. Security and Privacy

Checkout link is a sensitive bearer capability; protect issuance, scope, verifier, expiry and revocation. Proposed fragment exchange reduces server URL leakage with same-origin HTTPS and secure short-lived session. No-store, no-referrer, first-party resources, CSP, safe encoding, bounded requests and rate limits. No spending key, seed, viewing key, merchant bearer or node cookie on client. No third-party QR, analytics or explorer requests. Disable payment actions under unsafe conditions and avoid arbitrary return URL.

## 11. Risks and Open Questions

| Risk | Impact | Mitigation or decision |
|---|---|---|
| Leaked capability or guessing | Privacy exposure | High entropy, scoped verifier, short session, revocation, no URL query secret |
| Wrong network/receiver | Payment loss | Verified full immutable address, supported pool/network policy, wallet tests |
| Unverified QR URI | Misrouted amount/address | Address-only first profile, decoder/wallet matrix; defer URI |
| Unobserved or stale transfer | Duplicate sending | No certainty from absent observation, safe guidance, disable stale actions |
| Reorg/expired/late/overpaid | Wrong fulfillment assumption | Separate review and correction flags, merchant decision |
| Client clock drift or race | Incorrect expiry/status | Server-synchronized timer, authoritative refresh and scope cancellation |
| Third-party leakage or redirect | Confidentiality/phishing | No third-party assets, allowlisted explicit return |
| Missing public query contract | UI coupling/authorization gap | Review scoped grant and status ADR before implementation |

## 12. Acceptance Criteria

- [ ] Four stories meet applicable criteria.
- [ ] Customer accesses one committed invoice through revocable narrow capability, never merchant API key.
- [ ] Exact amount, network, validated receiver and QR/manual fallback pass actual supported wallet tests before enabling production instructions.
- [ ] Deadline, observed/confirmed amounts, stale and reorg corrections display independent states with no duplicate payment encouragement.
- [ ] No custody, key prompts, automatic refunds or insecure redirect.
- [ ] Accessibility, privacy, authorization and bounded polling tests pass.

## 13. Definition of Done

- [ ] Stories reviewed and implemented after core maturity gates.
- [ ] Grant/session, projection, eligibility and QR support ADRs approved.
- [ ] Unit, application, UI, security and accessibility tests pass; diagram aligned.
- [ ] Wallet interoperability, actual Orchard and real recovery tested before production.
- [ ] Required CI/review pass; contact/URI/fulfillment limitations and deferred operations documented.

## 14. Diagrams

![Proposed customer checkout wireframe](../../assets/diagrams/architecture/customer-checkout.svg)

[Editable Excalidraw source](../../assets/diagrams/architecture/customer-checkout.excalidraw)

Synthetic low-fidelity checkout and outcome guidance. QR placeholder is deliberately non-scannable; the mock recipient is invalid. No implemented UI or protocol is claimed.

## 15. References

- [Roadmap](../ROADMAP.md)
- [Glossary](../GLOSSARY.md)
- [EP-02](EP-02-invoice-management.md)
- [EP-03](EP-03-payment-detection-settlement.md)
- [EP-04](EP-04-wallet-integration.md)
- [EP-05](EP-05-rest-api.md)
- [EP-07](EP-07-merchant-dashboard.md)
- [Zecnero address types](https://docs.zecnero.org/docs/wallet/address-types)
- [Zecnero address formats](https://docs.zecnero.org/docs/integrators/address-formats)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
