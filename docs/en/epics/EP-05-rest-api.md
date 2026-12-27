---
id: EP-05
title: REST API
status: proposed
priority: MVP
milestone: v0.3.0
language: en
source_version: 1
---

# EP-05 — REST API

## 1. Context

ZMR Pay needs a stable inbound interface for merchants and integrators. EP-02 owns invoice creation and retrieval; EP-03 owns settlement and EP-04 owns outbound wallet and node integration. This epic targets v0.3.0 Developer Alpha alongside EP-06. No production funds are intended for alpha.

## 2. Objective

Expose authenticated invoice creation and retrieval with exact amounts, consistent status, merchant isolation, retry safety and a reviewed machine-readable HTTP contract.

## 3. Business Value

Merchants can integrate payment requests with shops and services; integrators can implement clients using a predictable contract without direct node or wallet access.

## 4. Scope

- [ ] Authenticated invoice creation
- [ ] Authenticated invoice retrieval and settlement view
- [ ] Credential lifecycle, merchant scoping and permission checks
- [ ] Versioned OpenAPI documentation and safe errors

## 5. Out of Scope

Customer checkout (EP-08), dashboard (EP-07), ecosystem SDKs (EP-09), webhook delivery (EP-06), public merchant registration, refunds, currency conversion, spending and unrestricted RPC forwarding.

## 6. Business Rules

| ID | Rule |
|---|---|
| BR-EP-05-001 | An authenticated principal determines merchant context; resource scope and operation permissions are mandatory. |
| BR-EP-05-002 | Monetary amounts are checked integer zatoshis internally and canonical decimal strings on the wire. |
| BR-EP-05-003 | Creation requires merchant-scoped idempotency; success only after durable commit. |
| BR-EP-05-004 | Retrieval returns a coherent view and exposes stale or unavailable observation separately; Paid may reverse. |
| BR-EP-05-005 | Typed transport DTOs and safe problem responses never expose wallet credentials, viewing keys or spending secrets. |
| BR-EP-05-006 | Versioned schemas and runtime contract tests must agree; alpha is not for production funds. |

## 7. Domain Concepts

Proposed inbound HTTP adapter maps authenticated requests to CreateInvoice and GetInvoice use cases, with MerchantPrincipal and InvoiceView. Existing repository, address provider, observer and settlement ports remain independent of HTTP. Proposed route surface:

| Method | Path | Permission | Success |
|---|---|---|---|
| POST | /api/v1/invoices | invoices:write | 201 creation; 200 committed replay |
| GET | /api/v1/invoices/{invoice_id} | invoices:read | 200 coherent owned view |

The POST requires an Idempotency-Key and accepts amount_zatoshis plus expires_at only. The API key is separate from wallet RPC credentials. Invoice state and observation readiness are independent. See US-019 through US-022 for proposed schemas and error mapping. Rust framework, persistence and OpenAPI tooling are not selected.

## 8. User Stories

| ID | Title | Priority | Status |
|---|---|---|---|
| [US-019](../user-stories/US-019-create-invoice-api.md) | Create an Invoice via REST | MVP | proposed |
| [US-020](../user-stories/US-020-retrieve-invoice-api.md) | Retrieve Invoice Status via REST | MVP | proposed |
| [US-021](../user-stories/US-021-authenticate-api.md) | Authenticate and Authorize API Requests | MVP | proposed |
| [US-022](../user-stories/US-022-openapi-contract.md) | Publish and Validate the API Contract | MVP | proposed |

## 9. Dependencies

| Epic | Reason | Blocking? |
|---|---|---|
| [EP-01](EP-01-domain-foundations.md) | Amount and address types | Yes |
| [EP-02](EP-02-invoice-management.md) | Creation, scoping, idempotency and queries | Yes |
| [EP-03](EP-03-payment-detection-settlement.md) | Settlement and freshness semantics | Yes for actual payment status |
| [EP-04](EP-04-wallet-integration.md) | Address provider and observation integrations | Yes for real wallet integration |
| EP-10 | Durable storage, credential management, TLS and operational recovery | Before production |

Start contract-first with US-022 and auth policy US-021, then implement US-019 and US-020 against fake ports. Run real adapter tests once dependencies are ready.

## 10. Security and Privacy

Authenticate each operation; enforce tenant scoping in application/repository, request limits, no-store, protected credential verifiers and TLS for exposed deployments. No spending keys, wallet tokens or node cookies enter inbound API. Redact logs, prevent arbitrary RPC forwarding and maintain least privilege.

## 11. Risks and Open Questions

| Risk | Impact | Mitigation / decision |
|---|---|---|
| Cross-merchant access | Confidentiality breach | Require scoped queries and negative tests |
| Retry after lost response | Duplicate invoice or address | Durable reservation, same-key retry, reconcile unknown |
| Stale Paid status | Premature fulfillment | Historical view with observation status, revision and corrections |
| Contract drift | Broken clients | OpenAPI validation and runtime integration tests |
| Numeric precision | Incorrect bills | Canonical decimal-string DTOs and checked arithmetic |
| Unapproved security/deployment design | Credential leakage | Review verifier, TLS profile and limits; EP-10 |
| Versioning, expiry, timing schema | Compatibility ambiguity | Resolve in ADR before stable contract |

## 12. Acceptance Criteria

- [ ] All four stories meet their criteria.
- [ ] Two endpoints work via authenticated, typed adapters, with exact amounts and consistent errors.
- [ ] Cross-merchant and unauthorized attempts have no side effects or leak.
- [ ] Idempotent creation and historical/corrective settlement behavior pass contract and failure tests.
- [ ] OpenAPI description validates; CI checks runtime against it.
- [ ] Local alpha workflow is reproducible and production prerequisites remain explicitly tracked.

## 13. Definition of Done

- [ ] Four stories reviewed and implemented.
- [ ] Relevant unit, application, HTTP integration and contract tests pass.
- [ ] Security review and relevant ADRs are complete.
- [ ] OpenAPI file, examples, diagrams and integrator guide are synchronized.
- [ ] Required CI checks and code reviews pass.
- [ ] Actual Orchard, reorg, persistence and operational production gaps are tracked; no production readiness claimed.

## 14. Diagrams

![Proposed REST API architecture](../../assets/diagrams/architecture/rest-api.svg)

[Editable Excalidraw source](../../assets/diagrams/architecture/rest-api.excalidraw)

The inbound adapter uses the existing payment domain rather than querying wallet RPC directly. External services remain behind outbound ports and private credentials.

## 15. References

- [Roadmap](../ROADMAP.md)
- [Vision](../VISION.md)
- [Glossary](../GLOSSARY.md)
- [EP-02](EP-02-invoice-management.md)
- [EP-03](EP-03-payment-detection-settlement.md)
- [EP-04](EP-04-wallet-integration.md)
- [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html)
- [OpenAPI Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)
