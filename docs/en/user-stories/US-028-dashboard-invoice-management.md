---
id: US-028
epic: EP-07
title: Create and Consult Invoices in the Dashboard
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# US-028 — Create and Consult Invoices in the Dashboard

## 1. User Story

**As a** merchant,  
**I want** to create payment requests and consult invoices through a user interface,  
**So that** I can accept ZMR payments without manually issuing HTTP requests or wallet commands.

## 2. Context

US-004/005/006/007 own immutable creation, address allocation, retrieval and expiry. US-019 defines exact amounts and merchant-scoped idempotency; US-020 exposes a coherent invoice view. The UI must not invent lifecycle rules or create addresses directly.

## 3. Scope

Proposed Invoices screen: paginated list with search by exact invoice ID or safe supported filter, settlement and expiration filters (independent), review/freshness indicators and a New invoice action. A form accepts ZMR amount as decimal text and a future expiry (display zone explicit); parse into exact zatoshi string using checked conversion, reject scientific notation, fractional precision above 8 decimals, zero/overflow and invalid dates. Server is authoritative for amount policy, network, threshold and time. Example "5.00000001" -> "500000001" zatoshis.

Before POST, show amount, network and expiry confirmation. Generate a unique idempotency key for each intentional submission using a secure random generator (prefer server-side creation intent under authenticated context); persist the normalized request and recovery reference through reload/uncertain responses via a protected server-side mechanism. Do not regenerate the key on double-click, retransmission, timeout or lost response. Same key/terms recover committed identity; unresolved requests display explicit recovery state. Editing terms creates a new intent only before submission or after old intent resolution/explicit tracked abandonment, never as an automatic retry. No wallet allocation before confirmation. Return invoice ID, validated address, exact amount, expiry, confirmation threshold, settlement, observation and timing/review. Provide explicit copy buttons for address and amount with feedback; if copy fails show selectable text. For now no QR/payment URI or public link until EP-08 validation; never present a mining address. Read-only detail and explicit refresh, no manual Mark paid action.

## 4. Out of Scope

Cancellation/editing issued invoice terms, customer-facing checkout, QR/URI protocol, payment address entry, direct withdrawal, fiat conversion, manual settlement overrides, invoice deletion.

## 5. Business Rules

- BR-01: Use application creation and read contracts, scopes and error mapping; merchant identity and network are server-derived. New list/search query contract requires explicit design, not an existing EP-05 route.
- BR-02: Validate client input for usability, then rely on authoritative server and domain validation. Use exact decimal conversion; no parseFloat/float monetary arithmetic.
- BR-03: Show review confirmation before first submit; block duplicate user actions, persist original idempotency key and terms for reload/recovery. Distinguish invalid terms, conflict, unavailable dependency and unknown outcome.
- BR-04: Only show success after committed API response; retain invoice ID/address across matching replay. No pending placeholder address, random address or client-created settlement.
- BR-05: Display independent settlement, expiration, freshness, timing and review flags. Historical Paid is labeled; expired invoice may receive late payments. No payment action authorizes delivery of external goods.
- BR-06: Merchant session and server permissions control actions: read-only user cannot create even if UI state is modified. Display safe errors; no raw RPC response, secret or private data in URL parameters beyond opaque invoice ID under authenticated no-store route.

## 6. Domain Model

Proposed InvoiceListQuery and InvoiceCreationForm DTO, InvoiceCreationIntent reference, InvoiceView, MoneyFormatter, CreateInvoice/GetInvoice application services. The form maps to US-019 request, not a second domain aggregate.

### Invariants

- INV-01: A successful UI action represents a durable committed invoice.
- INV-02: One deliberate creation intent cannot accidentally issue two invoices on retry.
- INV-03: No direct wallet RPC or spending capability in browser.

## 7. Acceptance Criteria

- [ ] AC-01: Create a 5.00000001 ZMR invoice with a future expiry; preview and committed detail display the exact value and assigned address.
- [ ] AC-02: Invalid amount/precision/expiry or required-field error is clearly shown without a creation request or address allocation for invalid form inputs; server rejection also handled.
- [ ] AC-03: Double-click, lost response and reload recovery reuse original intent/key and produce at most one committed invoice; unknown outcome remains visible until resolved.
- [ ] AC-04: Authorized list filters and detail show settled/expired/observation flags independently; foreign invoice yields same not-found UX as missing invoice.
- [ ] AC-05: Read-only/session-expired users cannot create; copy address/amount works or provides accessible fallback, and no UI marks an invoice Paid manually.

## 8. BDD Scenarios

```gherkin
Feature: Create and consult invoices in the dashboard

  Scenario: Exact monetary input (AC-01)
    Given a merchant with creation permission and an available backend
    When the merchant enters "5.00000001" ZMR and reviews the expiry
    And confirms creation
    Then the request amount is "500000001"
    And committed detail shows the exact amount and assigned address

  Scenario Outline: Reject invalid form inputs (AC-02)
    Given the merchant opens the new invoice form
    When the merchant enters <input>
    Then a field-specific accessible error is shown
    And no creation request is submitted
    Examples:
      | input |
      | zero amount |
      | negative amount |
      | 0.000000001 ZMR |
      | scientific notation |
      | expiry in the past |

  Scenario: Lost creation response (AC-03)
    Given a valid creation intent was sent with key K
    And the server response was lost
    When the browser reloads and the merchant resumes that intent
    Then the same request terms and key K are used
    And any committed response identifies the original invoice

  Scenario: Foreign invoice or missing invoice (AC-04)
    Given a merchant is authorized to consult their own invoices
    When the merchant visits an unknown or foreign invoice ID
    Then the same not-found screen is shown

  Scenario: Independent status fields (AC-04)
    Given an invoice is Expired, Paid and observation unavailable
    When its detail is shown
    Then Expired and historical Paid are displayed independently
    And the unavailable observation is explicit

  Scenario: Read-only merchant (AC-05)
    Given a session without invoices:write
    When the user attempts to create an invoice through the browser
    Then the server rejects the request
    And no address is created
    Given the user can read an assigned address
    Then a keyboard-accessible copy action or copy fallback is offered
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Text-to-atomic amount, expiry handling, state display, validation | AC-01–02, AC-04 |
| Application | Creation idempotency and scoped list/detail/recovery | AC-01–05 |
| UI integration | Double-click, reload, uncertain response, permissions, clipboard | AC-01–05 |
| E2E | Mock/Regtest create, retrieve and reorg status; accessible form | AC-01, AC-03–05 |

## 10. Implementation Tasks

- [ ] Agree UI list/filter contract, recovery references and session policy.
- [ ] Write exact amount and form/retry tests before building screens.
- [ ] Implement list/detail/form using application ports and scoped server-side creation intent.
- [ ] Verify copy fallback, keyboard, not-found equivalence and session revocation.

## 11. Security & Privacy

Use CSRF protection for cookie-authenticated mutations, server-side authorization, safe output encoding and no-store private invoice pages. Do not persist bearer credentials in browser. Use safe clipboard on explicit merchant action only; copied values remain sensitive. No spending seed, viewing key or wallet token enters UI.

## 12. Dependencies

US-004–007, US-009–014, US-019–022, US-027; EP-04 real address provider and EP-10 persistence. EP-08 owns public checkout and validated QR.

## 13. Open Questions

Approve expiry defaults/limits, decimal input localization, server-side intent recovery scope/retention, list filters/order and opaque cursor API. Decide whether to use BFF or server-rendered adapter and how to provide form antiforgery protection.

## 14. Definition of Done

- [ ] All acceptance criteria and applicable failure scenarios pass.
- [ ] Relevant unit, application and integration and accessibility tests pass.
- [ ] Formatting, lint and CI pass.
- [ ] Security and privacy review is complete; deferred work is tracked.
- [ ] Dashboard contracts, ADRs and relevant diagrams are aligned.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-07](../epics/EP-07-merchant-dashboard.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)
- [US-019](US-019-create-invoice-api.md)
- [US-020](US-020-retrieve-invoice-api.md)
