---
id: US-049
epic: EP-11
title: Select and Resolve Interface Languages
status: proposed
priority: cross-cutting
milestone: continuous
language: en
source_version: 1
---

# US-049 — Select and Resolve Interface Languages

## 1. User Story

**As a merchant or customer,  
**I want** to select a supported interface language,  
**So that** I can understand payment instructions and status without changing the underlying payment.

## 2. Context

Internationalization foundations can be built early, but the Merchant Dashboard and Customer Checkout are post-MVP (EP-07/08). Language availability must be advertised only after translation review and UI acceptance tests.

## 3. Scope

Propose a localization port with stable semantic message keys and typed parameters, resource catalogs, plural rules and locale resolution. Use the existing locale directory identifiers as target language set; real regional preferences (number/date formatting) remain separately resolved and validated. Start with canonical English. Allow explicit locale selection, then stored preference where appropriate, then negotiated supported browser language, then English fallback; respect user choice across navigation. On public checkout use only non-sensitive preferences, never embed merchant tokens, invoice identity or checkout grants into analytics or localization services. Unsupported or malformed locales resolve deterministically to documented supported fallback, not arbitrary paths. Implement accessibility-compatible language labels in their own language.

Keep domain status and error codes stable and language-independent. API response field names, enum values, identifiers, amount strings, network identifiers, signed webhook payload and signature input do not change with locale. Translate presentation only with named, typed placeholders and locale-aware plural rules; unknown keys result in observable bounded diagnostics and safe fallback. For critical payment instructions require a complete reviewed set for the selected language; if unavailable display clearly labeled canonical English payment view (or block actions when no safe rendering), never an empty safety warning or mixed misleading status. Noncritical missing strings may fall back with defined behavior. Avoid runtime remote translation of private invoice information. Establish pseudo-localization and locale-switch contract tests; no UI technology selection assumed.

## 4. Out of Scope

Building full dashboard or checkout here, changing API schema per locale, live machine translation, marketing claims of eight shipped locales.

## 5. Business Rules

- BR-01: Explicit supported user choice takes precedence; English is canonical fallback.
- BR-02: Localization cannot alter payment state, network, recipient, amount or authorization.
- BR-03: Critical instructions require reviewed complete catalog or clearly labeled safe fallback.
- BR-04: Catalog strings are presentation resources, not executable markup or business rules.
- BR-05: Locale preference is non-sensitive; no cross-merchant data leak or token propagation.

## 6. Domain Model

LocalePreference, LocaleResolver, MessageKey, MessageCatalog, LocalizedPresentation, CriticalMessageSet.

### Invariants

- INV-01: Switching locale cannot create, expire, pay or otherwise mutate an invoice.
- INV-02: Signed payload bytes and machine-readable contract are independent of locale.
- INV-03: Critical warnings cannot disappear because of an incomplete translation.

## 7. Acceptance Criteria

- [ ] AC-01: Supported locale resolution and fallback are deterministic for explicit, saved, browser and unsupported values.
- [ ] AC-02: Switching language preserves invoice state, amount and network and does not reissue grants or create invoices.
- [ ] AC-03: Catalog checks detect missing/invalid placeholders and critical translations; incomplete critical locale uses explicit safe fallback.
- [ ] AC-04: API and signed webhook golden fixtures are identical across locale choices.
- [ ] AC-05: Pluralization, pseudo-localization, safe message interpolation and user preference persistence are tested before announcing UI support.

## 8. BDD Scenarios

```gherkin
Feature: Interface localization
  Scenario: Explicit preference (AC-01)
    Given browser language is unsupported and a supported user choice exists
    When the interface resolves locale
    Then the explicit user choice is used
  Scenario: Switch checkout language (AC-02)
    Given an existing authorized checkout view
    When the customer changes language
    Then the same invoice and grant remain
    And financial terms and state do not change
  Scenario: Missing critical translation (AC-03)
    Given a catalog lacks a required safety warning
    When the checkout is rendered
    Then a clearly labeled safe canonical view is used or the action is blocked
  Scenario: Wire contract invariant (AC-04)
    Given the same canonical invoice and event fixture
    When presentation is rendered in two languages
    Then canonical API and signature input fixtures remain byte-identical
  Scenario: Catalog expansion (AC-05)
    Given pseudo-localized messages and pluralized confirmation counts
    When the interface renders them
    Then labels are correct and placeholders safely interpolated
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Locale resolution and message validation | AC-01,03,05 |
| Contract | Stable API/webhook fixture bytes | AC-04 |
| UI integration | Switch language, grants, fallback, preference | AC-02–03,05 |

## 10. Implementation Tasks

- [ ] Define locale resolver and message catalog ADR; choose libraries with supported plural and locale data.
- [ ] Inventory critical status/instruction messages and typed placeholders.
- [ ] Implement canonical English and pseudo-localized test catalog before optional locales.
- [ ] Add contract and UI acceptance tests when EP-07/08 are implemented.

## 11. Security & Privacy

Allowlist locale tags, escape interpolated content, prevent path traversal and script injection; no third-party translation of private data. Preserve checkout capability secrecy and never change raw signed payloads.

## 12. Dependencies

EP-01, EP-05/06 machine contracts; EP-07/08 for actual UI implementation; US-047/048 and US-050/051.

## 13. Open Questions

Choose frontend stack/catalog format and locale negotiation policy; decide scoped preference persistence and critical fallback UX.

## 14. Definition of Done

- [ ] All acceptance criteria and applicable failure scenarios pass.
- [ ] Relevant unit, application, integration and localization tests pass.
- [ ] Formatting, lint and CI pass.
- [ ] Security and privacy review is complete; deferred work is tracked.
- [ ] Localization contracts, ADRs and relevant diagrams are aligned.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-11](../epics/EP-11-internationalization-localization.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)
- [EP-08](../epics/EP-08-customer-checkout.md)
