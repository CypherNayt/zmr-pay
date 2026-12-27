# ZMR Pay — Product Backlog

Status: proposed Sprint 0 baseline, pending maintainer review. English canonical. This index points to the existing story files; their requirements, IDs and status remain authoritative. No implementation is marked complete.

## 1. Scope and priority

51 stories across 11 epics. Original scope: 32 MVP, 14 post-MVP, 5 cross-cutting. MoSCoW below is a proposed prioritization relative to the stable MVP. Must = required core release; Should = preferred follow-on or parallel work, not a core gate; Could = optional expansion; Won’t (MVP) = explicitly deferred from this release. Optional localization coverage does not waive safety tests for any shipped localized interface. Post-MVP work is outside the stable MVP even if labeled Should or Could.

| Must | Should | Could | Won’t (MVP) |
|---:|---:|---:|---:|
| 32 | 11 | 7 | 1 |

## 2. Epic overview

| Epic | Scope | Stories | Roadmap |
|---|---|---:|---|
| [EP-01 — Domain Foundations](epics/EP-01-domain-foundations.md) | MVP | 3 | v0.1.0 |
| [EP-02 — Invoice Management](epics/EP-02-invoice-management.md) | MVP | 4 | v0.1.0 |
| [EP-03 — Payment Detection & Settlement](epics/EP-03-payment-detection-settlement.md) | MVP | 7 | v0.2.0 |
| [EP-04 — Zecnero Wallet Integration](epics/EP-04-wallet-integration.md) | MVP | 4 | v0.2.0 |
| [EP-05 — REST API](epics/EP-05-rest-api.md) | MVP | 4 | v0.3.0 |
| [EP-06 — Webhook Notifications](epics/EP-06-webhook-notifications.md) | MVP | 4 | v0.3.0 |
| [EP-07 — Merchant Dashboard](epics/EP-07-merchant-dashboard.md) | post-MVP | 4 | v1.x |
| [EP-08 — Customer Checkout](epics/EP-08-customer-checkout.md) | post-MVP | 4 | v1.x |
| [EP-09 — Ecosystem Integrations](epics/EP-09-ecosystem-integrations.md) | post-MVP | 6 | v1.x |
| [EP-10 — Deployment & Operations](epics/EP-10-deployment-operations.md) | MVP | 6 | v0.4.0 |
| [EP-11 — Internationalization & Localization](epics/EP-11-internationalization-localization.md) | cross-cutting | 5 | continuous |

## 3. Complete story index

| Story | Title | MoSCoW | Milestone | Status |
|---|---|---|---|---|
| [US-001](user-stories/US-001-monetary-amount.md) | Monetary Amount | Must | v0.1.0 | proposed |
| [US-002](user-stories/US-002-payment-address.md) | Payment Address | Must | v0.1.0 | proposed |
| [US-003](user-stories/US-003-deposit-identity.md) | Deposit Identity | Must | v0.1.0 | proposed |
| [US-004](user-stories/US-004-create-invoice.md) | Create an Invoice | Must | v0.1.0 | proposed |
| [US-005](user-stories/US-005-unique-payment-address.md) | Allocate a Unique Payment Address | Must | v0.1.0 | proposed |
| [US-006](user-stories/US-006-get-invoice.md) | Consult an Invoice | Must | v0.1.0 | proposed |
| [US-007](user-stories/US-007-invoice-expiration.md) | Define Invoice Expiration | Must | v0.1.0 | proposed |
| [US-008](user-stories/US-008-detect-incoming-payment.md) | Detect an Incoming Payment | Must | v0.2.0 | proposed |
| [US-009](user-stories/US-009-track-confirmations.md) | Track Payment Confirmations | Must | v0.2.0 | proposed |
| [US-010](user-stories/US-010-partial-payment.md) | Handle Partial Payments | Must | v0.2.0 | proposed |
| [US-011](user-stories/US-011-overpayment.md) | Handle Overpayments | Must | v0.2.0 | proposed |
| [US-012](user-stories/US-012-reorganization-handling.md) | Handle Blockchain Reorganizations | Must | v0.2.0 | proposed |
| [US-013](user-stories/US-013-idempotent-deposit-processing.md) | Prevent Duplicate Payment Accounting | Must | v0.2.0 | proposed |
| [US-014](user-stories/US-014-late-payment.md) | Handle Late Payments | Must | v0.2.0 | proposed |
| [US-015](user-stories/US-015-wallet-rpc-client.md) | Communicate with the Wallet RPC | Must | v0.2.0 | proposed |
| [US-016](user-stories/US-016-watch-only-wallet.md) | Use a Watch-Only Wallet | Must | v0.2.0 | proposed |
| [US-017](user-stories/US-017-wallet-synchronization.md) | Verify Wallet Synchronization | Must | v0.2.0 | proposed |
| [US-018](user-stories/US-018-resume-wallet-observation.md) | Resume Wallet Observation After Interruption | Must | v0.2.0 | proposed |
| [US-019](user-stories/US-019-create-invoice-api.md) | Create an Invoice via REST | Must | v0.3.0 | proposed |
| [US-020](user-stories/US-020-retrieve-invoice-api.md) | Retrieve Invoice Status via REST | Must | v0.3.0 | proposed |
| [US-021](user-stories/US-021-authenticate-api.md) | Authenticate and Authorize API Requests | Must | v0.3.0 | proposed |
| [US-022](user-stories/US-022-openapi-contract.md) | Publish and Validate the API Contract | Must | v0.3.0 | proposed |
| [US-023](user-stories/US-023-publish-invoice-events.md) | Publish Invoice Events | Must | v0.3.0 | proposed |
| [US-024](user-stories/US-024-sign-webhooks.md) | Sign and Verify Webhook Notifications | Must | v0.3.0 | proposed |
| [US-025](user-stories/US-025-retry-webhook-delivery.md) | Deliver and Retry Webhook Notifications | Must | v0.3.0 | proposed |
| [US-026](user-stories/US-026-idempotent-webhook-processing.md) | Process Duplicate and Out-of-Order Webhooks | Must | v0.3.0 | proposed |
| [US-027](user-stories/US-027-merchant-payment-overview.md) | View Merchant Payment Overview | Should | v1.x | proposed |
| [US-028](user-stories/US-028-dashboard-invoice-management.md) | Create and Consult Invoices in the Dashboard | Should | v1.x | proposed |
| [US-029](user-stories/US-029-payment-history-review.md) | Review Payment History and Corrections | Should | v1.x | proposed |
| [US-030](user-stories/US-030-dashboard-health-integrations.md) | Monitor Synchronization and Integrations | Should | v1.x | proposed |
| [US-031](user-stories/US-031-open-customer-checkout.md) | Open a Scoped Customer Checkout | Should | v1.x | proposed |
| [US-032](user-stories/US-032-display-payment-instructions.md) | Display Verified Payment Instructions | Should | v1.x | proposed |
| [US-033](user-stories/US-033-track-checkout-payment-progress.md) | Track Payment Progress and Expiration | Should | v1.x | proposed |
| [US-034](user-stories/US-034-checkout-payment-outcome.md) | Communicate Payment Completion and Exceptions | Should | v1.x | proposed |
| [US-035](user-stories/US-035-merchant-integration-contract.md) | Define a Shared Merchant Integration Contract | Should | v1.x | proposed |
| [US-036](user-stories/US-036-woocommerce-integration.md) | Integrate WooCommerce | Could | v1.x | proposed |
| [US-037](user-stories/US-037-prestashop-integration.md) | Integrate PrestaShop | Could | v1.x | proposed |
| [US-038](user-stories/US-038-rust-sdk.md) | Publish a Rust SDK | Could | v1.x | proposed |
| [US-039](user-stories/US-039-typescript-sdk.md) | Publish a JavaScript and TypeScript SDK | Could | v1.x | proposed |
| [US-040](user-stories/US-040-zecmail-integration-spike.md) | Explore ZecMail Integration | Won’t (MVP) | v1.x | proposed |
| [US-041](user-stories/US-041-self-hosted-deployment.md) | Deploy a Self-Hosted Instance | Must | v0.4.0 | proposed |
| [US-042](user-stories/US-042-durable-persistence.md) | Persist Payment State Durably | Must | v0.4.0 | proposed |
| [US-043](user-stories/US-043-secrets-runtime-security.md) | Protect Secrets and Runtime Boundaries | Must | v0.4.0 | proposed |
| [US-044](user-stories/US-044-monitoring-health.md) | Monitor Health and Payment Operations | Must | v0.4.0 | proposed |
| [US-045](user-stories/US-045-backup-recovery.md) | Back Up and Recover an Instance | Must | v0.4.0 | proposed |
| [US-046](user-stories/US-046-upgrades-migrations.md) | Upgrade Safely and Migrate State | Must | v0.4.0 | proposed |
| [US-047](user-stories/US-047-multilingual-documentation.md) | Maintain Multilingual Documentation | Should | continuous | proposed |
| [US-048](user-stories/US-048-translation-workflow.md) | Contribute and Review Translations | Should | continuous | proposed |
| [US-049](user-stories/US-049-interface-localization.md) | Select and Resolve Interface Languages | Could | continuous | proposed |
| [US-050](user-stories/US-050-localized-payment-formatting.md) | Format Payment Data Without Losing Precision | Could | continuous | proposed |
| [US-051](user-stories/US-051-rtl-accessibility.md) | Support Right-to-Left and Accessible Interfaces | Could | continuous | proposed |

## 4. Recommended delivery order

See [Delivery dependencies](DELIVERY-DEPENDENCIES.md) for phase gates and the distinction between contract, implementation, and validation prerequisites. See [Sprint 0 audit](BACKLOG-AUDIT.md) for unresolved evidence and proposed changes. The roadmap remains the release reference.

1. Sprint 0: confirm monetary bounds, exact decoder/network policy, deposit identity, initial ADRs, CI and reproducible test environment. Start translation contribution track independently.
2. v0.1.0: EP-01 and EP-02 with pure-domain and fake/in-memory adapters; validate durable adapter contracts early.
3. v0.2.0: EP-04 and EP-03 as coordinated payment engine; implement required portions of US-042 and US-043 here, not after settlement.
4. v0.3.0: EP-05 and EP-06, durable credentials/event journal/queue before integration; developer alpha without real funds.
5. v0.4.0: integrate EP-10 operations with already implemented foundations; self-hosted beta without real funds.
6. v1.0.0: stable MVP only after all required acceptance and Mainnet-compatible Orchard, security, reorg, recovery and release gates.
7. v1.x: dashboard, checkout and ecosystem in reviewed order; UI localization with each advertised interface. No external integration or optional translation coverage is a core gate.

## 5. Working rules

- Use the story ID in GitHub Issues and branches/commits as specified by project conventions. Keep source story paths stable. Use one issue per actionable story; add implementation tasks as issue checklists or linked issues when needed.
- Proposed is not approved, ready, in progress or done. Record milestone/priority changes in review; avoid hidden status drift.
- Do not use a story as an implementation gate until blocking questions relevant to its slice are resolved.
- All acceptance tests and actual adapter/security evidence required by a story must pass before marking the relevant delivered scope complete. Fixture-only validation cannot close actual network or recovery gaps.
- Link [roadmap](ROADMAP.md), [contribution guidelines](../../CONTRIBUTING.md) and [Git conventions](GIT-CONVENTIONS.md).
