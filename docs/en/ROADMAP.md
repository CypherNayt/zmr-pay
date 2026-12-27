# ZMR Pay — Roadmap

## 1. Purpose

This roadmap describes the proposed development sequence for ZMR Pay. Releases are driven by validated capabilities, not fixed dates. The English document is canonical.

## 2. Epic overview

| ID | Epic | Scope | Dependencies |
|---|---|---|---|
| EP-01 | Domain Foundations | MVP | None |
| EP-02 | Invoice Management | MVP | EP-01 |
| EP-03 | Payment Detection & Settlement | MVP | EP-01, EP-02, EP-04 |
| EP-04 | Zecnero Wallet Integration | MVP | EP-01 |
| EP-05 | REST API | MVP | EP-02, EP-03 |
| EP-06 | Webhook Notifications | MVP | EP-03 |
| EP-07 | Merchant Dashboard | Post-MVP | EP-05 |
| EP-08 | Customer Checkout | Post-MVP | EP-05 |
| EP-09 | Ecosystem Integrations | Post-MVP | EP-05, EP-06 |
| EP-10 | Deployment & Operations | MVP | Cross-cutting |
| EP-11 | Internationalization & Localization | Cross-cutting | None |

## 3. Development sequence

![ZMR Pay release roadmap](../assets/diagrams/development/roadmap.svg)

[Editable Excalidraw source](../assets/diagrams/development/roadmap.excalidraw)

## 4. Sprint 0 — Project Foundations

- Establish licensing, documentation, contribution rules, CI and a versioned backlog.
- Validate wallet RPC, unique receiving addresses and incoming viewing keys.
- Record the Regtest payment experiment and its limitations.
- Validate mainnet-like Orchard behavior, synchronization, cursor recovery and reorganization handling before relying on them in production.
- Record architectural decisions through ADRs.

Exit criteria: initial backlog reviewed, reproducible development environment documented, technical risks identified and tracked.

## 5. v0.1.0 — Domain Core

EP-01 and EP-02: integer monetary amounts, identifiers, invoice creation, address allocation contracts and expiration rules. Use domain tests and in-memory adapters before production infrastructure.

Exit criteria: domain invariants and acceptance scenarios pass; no floating-point monetary arithmetic.

## 6. v0.2.0 — Payment Engine

EP-04 and EP-03: authenticated wallet RPC, watch-only operation, synchronization guards, durable deposit identity, confirmation tracking, partial and excess payments, late payments, idempotency and reorganization recovery.

Exit criteria: reproducible end-to-end payment tests, including restart and reorganization scenarios; no spending keys required by the gateway. Mainnet-like Orchard behavior must be validated.

## 7. v0.3.0 — Developer Alpha

EP-05 and EP-06: authenticated invoice API, status retrieval, OpenAPI documentation, signed webhooks, retry handling and duplicate-delivery semantics.

Exit criteria: integration tests and documented API contracts pass. Alpha is not intended for production funds.

## 8. v0.4.0 — Self-hosted Beta

EP-10: persistent storage, container deployment, health checks, independent node connectivity, backup and restore, operational documentation. Deployment and persistence work begins earlier where required.

Exit criteria: clean installation and recovery tests pass; operational and security limitations are documented.

## 9. v1.0.0 — Stable MVP

All MVP acceptance criteria pass. Validate mainnet-compatible payment flows, security boundaries, failure recovery, documentation and release reproducibility. Resolve release-blocking security findings before declaring production readiness.

The gateway must remain non-custodial. Merchants retain exclusive control over spending keys.

## 10. v1.x — Ecosystem Expansion

EP-07, EP-08 and EP-09: merchant dashboard, customer checkout, SDKs and e-commerce integrations. Prioritize these capabilities using community feedback after the core is stable.

## 11. Cross-cutting work

Security, testing, documentation, deployment and internationalization are continuous activities. EP-11 covers English, French, German, Italian, Spanish, Simplified Chinese, Russian and Arabic documentation, with future UI localization and RTL support. Translation review and availability are tracked separately from core release readiness.

## 12. Governance and release policy

Use GitHub Issues for actionable work and versioned User Stories for business requirements. Track dependencies and acceptance criteria in the backlog. Review roadmap changes through pull requests. Version numbers and sequencing are provisional; no calendar deadlines are implied.
