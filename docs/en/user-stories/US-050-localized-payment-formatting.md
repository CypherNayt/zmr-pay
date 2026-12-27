---
id: US-050
epic: EP-11
title: Format Payment Data Without Losing Precision
status: proposed
priority: cross-cutting
milestone: continuous
language: en
source_version: 1
---

# US-050 — Format Payment Data Without Losing Precision

## 1. User Story

**As a merchant or customer,  
**I want** localized but exact amounts, dates and payment references,  
**So that** I can read and enter payment information without ambiguity or accidental monetary changes.

## 2. Context

EP-01 defines exact integer atomic amounts; EP-05 represents payment amounts as exact strings on the wire. Locale-aware formatting is a presentation concern, not currency conversion. CLDR documents locale-specific decimal and grouping symbols.

## 3. Scope

Define a display formatter consuming exact typed amounts, timestamps and identifiers. ZMR uses eight decimal places per verified Regtest wallet output (one ZMR = 100000000 atomic units); retain EP-01 as authoritative range and monetary contract. Use integer/decimal arithmetic without binary floating point, no lossy conversion into JavaScript Number or locale parser. Display sufficient precision to represent the exact amount, using localized separators and digits only under a reviewed locale policy. Example: 150000000 atomic units = 1.50000000 ZMR; English 1.50000000, French 1,50000000. No fiat substitution, no rounding the actual payable amount, no hidden fee, no translating currency/network symbols. Where payment-critical, expose an unambiguous canonical ASCII amount with copy action and separate ZMR unit; show explicitly labeled canonical value in confirmation if locale input is accepted.

For an amount-entry UI, define a strict locale-specific grammar with no ambiguous grouping or mixed digit/separator systems; proposed initial policy ungrouped digits with exactly one documented decimal separator, at most eight fractional places, no exponent, sign or whitespace inside amount, and positive value within EP-01 bounds. Accept only reviewed digit mappings for selected locale; canonical ASCII input is an explicit separate mode if needed. Reject ambiguous or unsupported strings with localized error rather than guessing, truncating or rounding. Locale changes preserve previously parsed typed value or require revalidation before submission. Copy payment URI/QR and addresses from canonical typed data, never from localized DOM text. Keep confirmation counts numeric and exact, distinguish pending versus confirmed and corrections; preserve code values. 
Render dates with explicit timezone and locale, provide canonical UTC timestamp in machine-facing/export details. Expiry is derived from canonical server time and policy; timezone, browser clock and language never extend it. Canonical decimal strings, network, identifiers, address bytes, transaction hashes, payment URLs/QR payload and signed events stay unchanged across locales. Test exactness with minimum unit, large boundary, excess precision, French/German separators, Arabic-Indic digit policy and mixed-script input. Use golden fixtures independent of runtime locale data changes.

## 4. Out of Scope

Fiat rates, exchange conversion, changes to consensus/denominations, accepting every possible locale input syntax, relying on client formatting for authorization.

## 5. Business Rules

- BR-01: All payment arithmetic and wire formatting remain exact and locale-independent.
- BR-02: Formatting cannot round away a payable atomic unit; localized text and canonical copy represent the same value.
- BR-03: Strict parsing rejects ambiguity, excess precision, mixed separators and unsupported digits.
- BR-04: Expiry and confirmation policy are based on canonical evidence/time, never display locale.
- BR-05: Address, QR, network and reference strings are not translated, normalized or reconstructed from presentation text.

## 6. Domain Model

LocalizedAmountFormatter, StrictAmountParser, CanonicalAmount, TimeZonePreference, PaymentDisplayModel.

### Invariants

- INV-01: Formatting an exact amount never changes atomic units.
- INV-02: Accepted input round-trips to one canonical value or is rejected.
- INV-03: A locale/timezone change never modifies expiry instant or the recipient.

## 7. Acceptance Criteria

- [ ] AC-01: Known integer fixtures render losslessly in supported languages, including one atomic unit and approved upper boundary.
- [ ] AC-02: Strict parsing normalizes only allowed representations and rejects ambiguous grouping, overprecision, exponent, signs or unsupported mixed digits.
- [ ] AC-03: Copy and QR fixtures are identical canonical amount/address/network bytes across locales; copy feedback is localized only.
- [ ] AC-04: Time display changes with locale/timezone but canonical timestamp and expiry decision do not.
- [ ] AC-05: Changing locale with edited amounts preserves canonical typed value or requires explicit revalidation; UI tests show exact confirmation and no hidden rounding.

## 8. BDD Scenarios

```gherkin
Feature: Exact localized payment presentation
  Scenario Outline: Lossless display (AC-01)
    Given the invoice value is <units> atomic units
    When it is rendered using the selected supported locale
    Then the display represents the exact value without rounding
    Examples:
      | units |
      | 1 |
      | 150000000 |
      | approved maximum from EP-01 |
  Scenario Outline: Reject unsafe amount syntax (AC-02)
    Given amount input has <problem>
    When the strict locale parser validates it
    Then input is rejected rather than guessed or rounded
    Examples:
      | problem |
      | ambiguous grouping separator |
      | ninth fractional digit |
      | exponent notation |
      | unsupported mixed digit scripts |
  Scenario: Copy canonical payment data (AC-03)
    Given an invoice with a tested canonical address and amount
    When the customer changes locale and copies or scans payment data
    Then canonical amount, recipient and network remain byte-identical
  Scenario: Timezone change (AC-04)
    Given an invoice has a canonical expiry instant
    When the user changes timezone
    Then the displayed time changes appropriately
    And the expiry decision is unchanged
  Scenario: Editing and locale switch (AC-05)
    Given the merchant has typed an unsubmitted localized amount
    When the locale changes
    Then the exact parsed value is preserved or revalidation is required
    And no guessed amount is submitted
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit/property | Exact format/parse and monetary boundaries | AC-01–02 |
| Contract | Copy/QR/API canonical bytes | AC-03 |
| UI integration | Locale switch, exact confirmation, time/expiry | AC-04–05 |
| Negative | Unicode digit, separator and precision ambiguity | AC-02–03 |

## 10. Implementation Tasks

- [ ] Agree amount input grammar, locale digit policy and exact formatting ADR against EP-01.
- [ ] Implement integer-based formatting and strict parser with boundary/property fixtures.
- [ ] Integrate canonical copy/QR and explicit timezone presentation when UI exists.
- [ ] Add cross-locale fixtures, browser tests and expiry edge cases.

## 11. Security & Privacy

Reject hidden/control characters in canonical inputs rather than silently stripping or transforming. Isolate visual formatting from copy and signing; confirm network and exact amount. Never expose private data to localization telemetry.

## 12. Dependencies

EP-01 amount/time model; EP-05 API; EP-07/08 UI; US-049/051.

## 13. Open Questions

Approve fractional display policy, canonical copy format and supported regional numeral systems; confirm EP-01 numeric range and architecture-specific exact type.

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
- [Unicode CLDR numbers](https://unicode.org/reports/tr35/tr35-numbers.html)
