---
id: US-031
epic: EP-08
title: Open a Scoped Customer Checkout
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# US-031 — Open a Scoped Customer Checkout

## 1. User Story

**As a** customer,  
**I want** to open a dedicated payment request shared by the merchant,  
**So that** I can see the exact invoice without signing into a merchant dashboard or exposing unrelated payment data.

## 2. Context

EP-05 only defines authenticated merchant invoice creation and lookup. EP-07 defines private merchant UI. A customer needs a deliberately narrower read capability, not a merchant API credential or authorization inferred from InvoiceId.

## 3. Scope

Proposed checkout grant: an authorized merchant creates a shareable, read-only capability bound to exactly one committed invoice, merchant and network. Grant has an independent access expiry and active/revoked state. Generate an opaque random secret with at least 256 bits entropy, store a protected one-way verifier and nonsecret grant ID, and return the secret only on issuance through a protected merchant response. New grant issuance/revocation requires explicit permission; rotating a lost link does not change the invoice, allocated address, or payment terms.

Proposed link design (illustrative, no live URL/token): /checkout#<opaque-grant>. Fragment is used to avoid transmitting the grant in a normal navigation HTTP request. The first-party bootstrap reads the fragment, removes it using safe history replacement, and exchanges it via a bounded same-origin HTTPS POST body for a short-lived, read-only checkout session scoped to that grant and invoice. Check Origin and content type; never use URL query/path as fallback for secrets. Do not retain raw grant in browser storage, logs, analytics or error reports. Session cookie is Secure, HttpOnly, SameSite with server-side expiry/revocation; bind each page/view request to its authorized invoice through a scoped nonsecret checkout handle, including when several checkout tabs exist. No merchant login session or API key reused. No capability material in the page URL after exchange. Reusable grants permit return visits while active; exchange does not create (or mutate) invoices, allocate addresses, record deposits or mark Paid. If URL fragments are stripped by sharing clients, show neutral guidance to request a fresh link.

Checkout grant lifetime is intentionally separate from invoice expiry. A customer can inspect a late/expired invoice or a subsequent correction while access grant remains active, including after reload; revoked/expired grant/session denies access but does not stop wallet observation or affect funds. Merchant can issue a replacement link for the same invoice. No public directory or search by invoice ID. New grant issuance, exchange, status and revocation contracts must be reviewed and are not existing EP-05 routes.

## 4. Out of Scope

Merchant self-service account registration, public invoice enumeration, any spending/recovery seed prompt, payment processor custody, contact data collection, arbitrary redirect, invoice modification or refund.

## 5. Business Rules

- BR-01: Only the authorized invoice owner with appropriate share/revoke authority can issue or revoke grants. Scope and address derive from the committed invoice, never client-supplied identity.
- BR-02: One unguessable capability per grant: protect at rest, issue once, bound expiry, validate session on every view, deny revoked/expired grants and invalidate sessions after revocation. Define in-flight race semantics.
- BR-03: Public bootstrap, exchange and read projection must reveal no invoice fields before authorization. Missing/invalid/foreign/expired/revoked access returns neutral unavailable UX without resource existence leakage.
- BR-04: Serve same-origin HTTPS, no-store, no-referrer, restrictive CSP, no third-party resources/analytics by default. Redact grant/session/body and route handles from logs; rate limit exchange and status requests, limit body size.
- BR-05: Grant access expiry and invoice expiry are independent; replacing link preserves invoice identity/terms. No automatic new invoice or address after expired access or browser refresh.
- BR-06: View provides minimal merchant identity label (approved safe merchant display name), invoice reference if permitted, amount, network, validated payment instructions and safe status. No merchant history, node details, other invoices, customer identity or credentials.

## 6. Domain Model

Proposed CheckoutGrant, grant verifier, CheckoutSession, CheckoutHandle and CheckoutView read projection. Server maps grant to verified merchant/network/invoice scope. New application permission for grant issuance and revocation; no Invoice aggregate mutation by view.

### Invariants

- INV-01: A grant authorizes only one invoice read projection.
- INV-02: No URL bearer secret transmitted to wallet or merchant API; no payment state change on open.
- INV-03: Grant/session revocation cannot alter invoice accounting or allocated receiver.

## 7. Acceptance Criteria

- [ ] AC-01: Authorized merchant issues a grant for one committed invoice; customer opens it on HTTPS, removes fragment, exchanges securely and sees only scoped view.
- [ ] AC-02: Missing/invalid/revoked/expired grant or mismatched checkout handle cannot expose invoice existence/fields or access another invoice.
- [ ] AC-03: After expiry of the invoice an active grant still permits historical/status review without changing the invoice; replacement link keeps identical terms and address.
- [ ] AC-04: Credential values never enter HTTP URL query/path, browser persistent storage, third-party network requests or logs; rate/bounds and secure cookie/session lifecycle verified.
- [ ] AC-05: Reload and multiple independent checkout tabs retain correct authorization, while grant revocation invalidates later reads and stops display of sensitive data.

## 8. BDD Scenarios

```gherkin
Feature: Open a scoped customer checkout

  Scenario: Exchange legitimate grant (AC-01)
    Given merchant A has a committed invoice and permission to share it
    When A issues the grant and the customer opens the checkout
    Then the fragment is removed and exchanged in a bounded same-origin POST
    And the established session can read only the granted invoice

  Scenario Outline: Reject unauthorized access (AC-02)
    Given checkout access is <problem>
    When a customer requests invoice data
    Then a neutral link-unavailable screen is displayed
    And no invoice fields are exposed
    Examples:
      | problem |
      | invalid grant |
      | missing grant or session |
      | revoked grant |
      | expired grant |
      | unrelated checkout handle |

  Scenario: Invoice expired but access remains valid (AC-03)
    Given a valid grant for an expired invoice
    When the customer reopens the checkout
    Then historical or current status is available according to evidence
    And no new invoice or receiving address is created
    Given the merchant replaces the grant
    Then its new grant references the same invoice and address

  Scenario: Protect link secret (AC-04)
    Given a customer opens a legitimate fragment link
    When the exchange and status requests are captured in a test harness
    Then no grant is in the HTTP URL or third-party requests
    And no secret is retained in browser persistent storage or logs

  Scenario: Multiple tabs and revocation (AC-05)
    Given two checkouts for different invoices in two tabs
    When both are reloaded
    Then each reads only its own authorized view
    When one grant is revoked
    Then subsequent reads for that grant are denied and its private view is cleared
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Grant state, bounds, scope and projection validation | AC-01–03 |
| Application | Issuance/revocation, session lifecycle and independent invoice expiry | AC-01–05 |
| HTTP/UI integration | Fragment exchange, cookie, origin, no-store, rate limits, multitab | AC-01–05 |
| Security | Secret redaction, no third-party egress, access isolation and token guessing | AC-02, AC-04–05 |

## 10. Implementation Tasks

- [ ] Agree lifecycle, permission, scoped session/handle and public read projection ADR.
- [ ] Write access and secret leak tests before implementing grant issuance/exchange.
- [ ] Implement bounded same-origin bootstrap and view through domain read service.
- [ ] Validate revocation, expired-invoice review, multitab, no-referrer and no-store behavior.

## 11. Security & Privacy

The share link is itself sensitive; anyone possessing an active grant may view its minimal invoice details. Merchant must distribute it through a trusted channel. Fragments reduce server URL leakage but do not protect from malicious extensions, screenshots, copied links or compromised device; no third-party scripts. Prevent XSS, token replay outside grant scope, cache and referrer leakage. Never embed merchant or wallet credentials.

## 12. Dependencies

US-004–007, US-019–022, US-028; EP-07 merchant session/permissions; EP-10 secure deployment and durable grants. New capability-specific query and session are not existing EP-05 routes.

## 13. Open Questions

Approve access lifetime after invoice expiry, revocation and multitab/session handling, merchant issuance interface/permissions, rate limits, verifier and retention, share channel compatibility. Decide whether a reviewed alternative capability design is preferred.

## 14. Definition of Done

- [ ] All acceptance criteria and applicable failure scenarios pass.
- [ ] Relevant unit, application and integration and accessibility tests pass.
- [ ] Formatting, lint and CI pass.
- [ ] Security and privacy review is complete; deferred work is tracked.
- [ ] Checkout contracts, ADRs and relevant diagrams are aligned.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-08](../epics/EP-08-customer-checkout.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)
- [EP-05](../epics/EP-05-rest-api.md)
- [EP-07](../epics/EP-07-merchant-dashboard.md)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
