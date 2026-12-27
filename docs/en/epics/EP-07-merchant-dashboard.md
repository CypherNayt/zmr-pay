---
id: EP-07
title: Merchant Dashboard
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# EP-07 — Merchant Dashboard

## 1. Context

ZMR Pay has proposed invoice, payment observation, wallet integration, merchant REST and webhook contracts. The roadmap places the merchant dashboard after the stable MVP in v1.x ecosystem expansion. This epic defines user-facing screens over scoped application services; no frontend framework or live UI implementation is selected.

## 2. Objective

Give merchants a private, accessible interface for invoice creation/retrieval, invoice-attributed payment overview, correction-aware activity and read-only observation/integration diagnostics. Preserve non-custodial operation and exact domain semantics.

## 3. Business Value

A merchant who does not use a terminal can request payment, understand confirmation progress, identify exceptions and monitor delivery issues. Integrators and operators use the same authoritative backend rather than duplicating payment logic in UI.

## 4. Scope

- [ ] Payment overview with coherent filters and exact totals
- [ ] Invoice list, create/retrieve and safe retry UX
- [ ] Merchant activity and review timeline
- [ ] Synchronization and read-only integration health

## 5. Out of Scope

Public customer checkout or QR/URI (EP-08), wallet spending, seed/viewing key management, fiat conversion, accounting reports/export, multi-user administration/self-registration, public credential management, privileged operator controls, arbitrary callback URLs and production launch.

## 6. Business Rules

| ID | Rule |
|---|---|
| BR-EP-07-001 | Server-scoped merchant and network queries/actions; UI never grants permission. |
| BR-EP-07-002 | Monetary values stay exact atomic integers/string DTOs; overview labels invoice cohort totals, not wallet balance. |
| BR-EP-07-003 | Creation UI follows US-019 idempotency and commit boundary; no hidden retry with new key. |
| BR-EP-07-004 | Settlement, expiry, observation and review flags are independent; reorg corrections visible. |
| BR-EP-07-005 | UI accesses only authorized application interfaces; no direct wallet/node or secret leakage. |
| BR-EP-07-006 | All screens support loading, empty, stale/unavailable and error states, keyboard and responsive navigation. |

## 7. Domain Concepts

Proposed application query views: MerchantOverviewView, InvoiceListItem, InvoiceView, InvoiceActivityPage, MerchantHealthView, IntegrationSummaryView. A presentation adapter (server-rendered or same-origin BFF + browser) calls authorized application ports or scoped API client. Existing invoice creation/detail contracts from EP-05 remain; aggregate, list, history, health and integration metadata require new scoped query contracts approved before implementation. Do not treat them as existing routes.

| Screen | Purpose | Primary actor |
|---|---|---|
| Overview | invoice cohort totals, recent invoices, observation state | merchant |
| Invoices | list, create, consult, copy validated request details | merchant with appropriate permissions |
| Activity | chronological event/deposit summaries and corrections | merchant |
| Integrations & Health | read-only observer and delivery metadata, operator guidance | merchant / authorized operator |

Shared web security proposal: operator-provisioned authenticated browser session with server-side identity-to-merchant binding and least privilege; use secure HttpOnly SameSite cookie, HTTPS, login/session rotation, bounded idle/absolute expiry, revocation/logout, CSRF token/origin checks for mutations and output escaping/CSP. Never reuse long-lived REST bearer keys as browser session or store them in local/session storage. BFF calls application service using verified principal; if separate API client is used, credentials remain server side and are scoped. Clear private data and cancel in-flight polling on logout/context change; use no-store responses. Authentication mechanism, roles, framework and deployment profile require ADR. No third-party tracking by default. Accessible design target WCAG 2.2 AA; test keyboard, responsive and screen reader behavior; no claim of conformity before audit.

## 8. User Stories

| ID | Title | Priority | Status |
|---|---|---|---|
| [US-027](../user-stories/US-027-merchant-payment-overview.md) | View Merchant Payment Overview | post-MVP | proposed |
| [US-028](../user-stories/US-028-dashboard-invoice-management.md) | Create and Consult Invoices in the Dashboard | post-MVP | proposed |
| [US-029](../user-stories/US-029-payment-history-review.md) | Review Payment History and Corrections | post-MVP | proposed |
| [US-030](../user-stories/US-030-dashboard-health-integrations.md) | Monitor Synchronization and Integrations | post-MVP | proposed |

## 9. Dependencies

| Epic | Reason | Blocking? |
|---|---|---|
| [EP-01](EP-01-domain-foundations.md) | Exact amounts and address validation | Yes |
| [EP-02](EP-02-invoice-management.md) | Create, retrieve and expiry | Yes |
| [EP-03](EP-03-payment-detection-settlement.md) | Settlement, observation and corrections | Yes |
| [EP-04](EP-04-wallet-integration.md) | Observation readiness and verified address allocation | Yes for real environment |
| [EP-05](EP-05-rest-api.md) | Authenticated invoice contract; extension queries reviewed here | Yes |
| [EP-06](EP-06-webhook-notifications.md) | Event history and delivery health | Yes for integration summary |
| EP-10 | Persistent read models, browser session/secrets, deployment | Before exposure |
| EP-11 | Translatable design and future RTL support | Cross-cutting |

Agree shared session/authorization and read contracts first. Develop using synthetic fixtures and mocked ports; verify actual wallet flows and failure behavior before production. EP-08 customer checkout is separate.

## 10. Security and Privacy

Merchant data is private. Enforce server-side ownership and permissions on all actions and query extensions. Protect same-origin sessions, CSRF, XSS, credential storage, logout and no-store. Never expose seed, spending/viewing keys, wallet tokens, node cookies, raw RPC diagnostics or webhook secrets. No automatic third-party analytics or explorer requests. Operator configuration remains in trusted channel unless separately reviewed.

## 11. Risks and Open Questions

| Risk | Impact | Mitigation or decision |
|---|---|---|
| Cross-merchant data/cache leak | Confidentiality breach | Scoped query and session tests, no-store, clear context |
| Floating point / aggregate ambiguity | Incorrect merchant totals | Backend checked amounts, exact formatter, cohort definition |
| Duplicate invoice after timeout | Extra invoice/address | Persist same intent/key; explicit unresolved state |
| Stale Paid or reorg | Incorrect fulfillment | Separate freshness and review indicators, correction timeline |
| Missing query API | UI coupled to storage | Explicit new read contracts and ADR |
| Browser token or CSRF leak | Unauthorized actions | Secure session, server credentials, CSRF and security review |
| Framework/timezone/RTL decision | UX or maintenance risk | Review design and localization, no framework chosen |
| Exposed operator controls | Unauthorized config | Read-only view and operator guidance; separate privileged scope |

## 12. Acceptance Criteria

- [ ] Four stories meet applicable criteria.
- [ ] Overview, Invoices, Activity and Integrations & Health screens use authorized application services with coherent exact values.
- [ ] Session expiry, wrong-merchant, failed query, stale observation, unknown creation, reorg and retry states are tested.
- [ ] No gateway spending or sensitive credentials in client/UI; all privileged configuration remains separate.
- [ ] Accessibility target and responsive workflows reviewed and tested.
- [ ] New query/session contracts and dependencies are explicitly documented.

## 13. Definition of Done

- [ ] User stories reviewed and implemented after core maturity gates.
- [ ] Relevant unit, application, UI, security and accessibility tests pass.
- [ ] Query schema and session/role ADRs approved, UI diagram aligned.
- [ ] Private deployment and producer/consumer contracts reviewed, real Orchard and recovery prerequisites satisfied for production.
- [ ] CI, peer review and documentation pass; deferred operator/checkout features tracked.

## 14. Diagrams

![Proposed merchant dashboard wireframe](../../assets/diagrams/architecture/merchant-dashboard.svg)

[Editable Excalidraw source](../../assets/diagrams/architecture/merchant-dashboard.excalidraw)

Illustrative synthetic low-fidelity dashboard navigation and payment overview, not an implemented interface or a required graphic identity. Backend authority and independent status remain unchanged.

## 15. References

- [Roadmap](../ROADMAP.md)
- [Glossary](../GLOSSARY.md)
- [EP-02](EP-02-invoice-management.md)
- [EP-03](EP-03-payment-detection-settlement.md)
- [EP-04](EP-04-wallet-integration.md)
- [EP-05](EP-05-rest-api.md)
- [EP-06](EP-06-webhook-notifications.md)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
