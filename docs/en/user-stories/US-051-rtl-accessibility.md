---
id: US-051
epic: EP-11
title: Support Right-to-Left and Accessible Interfaces
status: proposed
priority: cross-cutting
milestone: continuous
language: en
source_version: 1
---

# US-051 — Support Right-to-Left and Accessible Interfaces

## 1. User Story

**As an Arabic-speaking or accessibility-dependent user,  
**I want** an interface that respects reading direction and assistive technology,  
**So that** I can safely read payment details and complete the same actions as other users.

## 2. Context

Arabic requires right-to-left page direction. Mixed-direction content such as Latin addresses, transaction IDs and amounts needs explicit isolation; W3C internationalization guidance describes bidi markup. German and Russian may need longer labels; Chinese requires suitable glyph coverage. Accessible UI must be tested rather than assumed.

## 3. Scope

For future web dashboard and checkout, set actual document language and base direction (ar RTL; others LTR in the planned set). Use semantic markup and direction-aware logical layout, mirrored navigation where meaningful, correct keyboard/focus order, accessible names, error association and status announcements. Do not blindly mirror copy/QR symbols, code, addresses, txids, network IDs, canonical amounts or technical references. Render fixed-format identifiers and canonical amounts as isolated LTR text (e.g. tightly scoped direction/isolation markup); render untrusted free text with safe direction handling and escaping, never treat it as markup. Copy directly from original validated canonical model; verify displayed/copy/QR bytes match and never embed invisible directional characters into copied address or amount. Reject invalid canonical ASCII identifiers rather than normalizing lookalikes; isolate localized neighboring punctuation. Long addresses should wrap safely while retaining full accessible value and copy access; no truncation that hides critical payment information without full reveal.

Test responsive narrow/wide layouts, keyboard-only navigation, focus visibility, semantic headings, zoom/reflow, contrast, screen-reader reading order, dynamic confirmation updates and appropriate font fallback/shaping. Use representative native language strings and pseudo-localization for expansion. Provide complete Arabic critical instructions or clearly labeled safe English fallback as defined in US-049; never advertise Arabic UI support until native review and real browser/assistive test results are recorded. Proposed accessibility target WCAG 2.2 AA for delivered web interfaces; confirm applicable requirements and perform manual tests, no certification claim. Documentation mirrors may use platform-supported RTL rendering; if GitHub Markdown cannot reliably render mixed-direction content, preserve source and use reviewed readable layout alternatives rather than inserting unsafe hidden controls.

## 4. Out of Scope

Changing recipient address syntax, replacing accessible labels with flags alone, accessibility certification, implementing full future UI now.

## 5. Business Rules

- BR-01: Base direction follows supported UI language; technical literals keep intended order.
- BR-02: Never inject invisible directional characters into canonical payment data or clipboard.
- BR-03: All key payment tasks work with keyboard, zoom and screen reader in tested supported locales.
- BR-04: Critical text stays readable, complete and semantically equivalent in RTL and LTR.
- BR-05: Advertised language/accessibility support is based on actual review and tests.

## 6. Domain Model

DirectionPolicy, IsolatedTechnicalText, AccessiblePaymentView, AccessibilityTestMatrix.

### Invariants

- INV-01: Displayed, copied and encoded canonical recipient values are consistent.
- INV-02: RTL layout cannot obscure network, amount, confirmation status or critical warning.
- INV-03: Changing direction does not alter authorization or domain state.

## 7. Acceptance Criteria

- [ ] AC-01: Arabic page uses correct language and direction and responsive layout, with canonical technical fields isolated and legible.
- [ ] AC-02: Mixed Arabic/Latin payment fixtures preserve original address, txid, amount and QR bytes; malicious bidi/lookalike canonical inputs are rejected.
- [ ] AC-03: Keyboard-only and screen-reader testing confirms labeled controls, meaningful focus order, warnings and status updates.
- [ ] AC-04: Long German/Russian strings, Chinese glyphs, Arabic shaping and narrow/zoomed layouts retain readable critical content.
- [ ] AC-05: Arabic and other claimed locales have recorded native review and accessibility test matrix; incomplete languages use safe fallback or are unavailable.

## 8. BDD Scenarios

```gherkin
Feature: Right-to-left and accessible payment interfaces
  Scenario: Arabic checkout layout (AC-01)
    Given the reviewed Arabic catalog is selected
    When the checkout renders at a supported viewport
    Then the page declares Arabic and RTL direction
    And canonical payment fields retain their intended LTR order
  Scenario: Mixed-direction payment data (AC-02)
    Given Arabic instructions surround a validated Latin-script address
    When the user copies or scans the recipient
    Then the canonical bytes remain unchanged
    Given a canonical identifier contains an injected bidi control
    Then validation rejects it
  Scenario: Keyboard and screen reader (AC-03)
    Given a user navigates without a mouse
    When the payment view updates confirmations or warnings
    Then controls and status are accessible in meaningful order
  Scenario: Text expansion and reflow (AC-04)
    Given representative expanded strings and a narrow zoomed layout
    When the interface renders
    Then payment details and warnings remain readable and reachable
  Scenario: Incomplete review (AC-05)
    Given a locale has not passed the critical translation or accessibility review
    When supported UI locales are listed
    Then the unvalidated locale is not advertised as fully supported
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Direction policy and canonical text validation | AC-01–02 |
| Browser | RTL/LTR render, clipboard, QR, zoom and reflow | AC-01–02,04 |
| Manual accessibility | Keyboard, screen reader and native-language review | AC-03–05 |
| Security | Bidi/control/lookalike negative fixtures | AC-02 |

## 10. Implementation Tasks

- [ ] Define direction and technical literal component policy before UI implementation.
- [ ] Create mixed-script synthetic fixtures and invalid input tests.
- [ ] Add logical layout and accessible payment component requirements to EP-07/08 implementation.
- [ ] Run browser, keyboard, screen-reader and native-language review; record compatibility matrix.

## 11. Security & Privacy

Use semantic direction markup, validated canonical text and escaped untrusted content, not invisible controls in identifiers. Preserve checkout secrets and avoid real payment screenshots in public issues. Reject unsupported address characters using canonical validation rather than silently correcting.

## 12. Dependencies

US-049/050; EP-07/08 future interfaces; EP-01 canonical identifier/amount validation.

## 13. Open Questions

Choose browser and assistive technology test matrix, fonts and documentation RTL rendering approach; verify accessibility target and review resources.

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
- [W3C inline bidi markup examples](https://www.w3.org/International/articles/inline-bidi-markup/bidi_examples.html)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
