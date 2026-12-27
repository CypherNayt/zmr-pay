---
id: EP-11
title: Internationalization & Localization
status: proposed
priority: cross-cutting
milestone: continuous
language: en
source_version: 1
---

# EP-11 — Internationalization & Localization

## 1. Context

ZMR Pay is a community-driven non-custodial Rust gateway. English is the canonical documentation language. The roadmap identifies eight documentation locales and future UI localization including RTL. This is cross-cutting work, independent of all-language completion for core releases.

## 2. Objective

Make documentation and later user interfaces accessible across languages while preserving exact payment semantics, stable contracts and security boundaries.

## 3. Business Value

Contributors can participate in their language without creating separate products or diverging specifications. Merchants and customers can read payment instructions safely; errors caused by ambiguous formats and direction are reduced.

## 4. Scope

- English canonical documentation and seven community translation directories.
- Source revision tracking, missing/draft/reviewed/stale visibility, glossary and reviewed PR workflow.
- Future interface locale resolution and message catalogs, critical fallback.
- Exact locale-aware amounts, dates and canonical copy/QR.
- RTL Arabic, mixed-direction text safety and accessible interfaces.

## 5. Out of Scope

Immediate full translation of every document; mandatory all-language completion before MVP; implementing dashboard/checkout here; per-language API or monetary rules; automatic fiat conversion; live machine translation of private payment data.

## 6. Business Rules

- Canonical English determines normative requirements; all languages share IDs, story status and business logic.
- Translation availability is tracked separately from release readiness. No unreviewed locale advertised as complete.
- Stable machine-readable API, exact monetary arithmetic, signed webhook bytes, network and identifiers are not localized.
- Missing critical payment language uses explicit safe fallback or blocks the action.
- Arabic UI uses RTL layout while canonical technical strings remain isolated and unchanged.
- Community translations use normal short-lived branches and reviewed PRs; no long-lived language branches.

## 7. Domain Concepts

DocumentationLocale, CanonicalDocumentId, SourceRevision, TranslationRecord, ReviewDecision, LocaleResolver, MessageCatalog, LocalizedAmountFormatter, StrictAmountParser, DirectionPolicy, AccessiblePaymentView.

| Locale | Language | Direction |
|---|---|---|
| en | English (canonical) | LTR |
| fr | French | LTR |
| de | German | LTR |
| it | Italian | LTR |
| es | Spanish | LTR |
| zh-CN | Simplified Chinese | LTR |
| ru | Russian | LTR |
| ar | Arabic | RTL |

## 8. User Stories

| ID | Story | Scope |
|---|---|---|
| US-047 | [Maintain Multilingual Documentation](../user-stories/US-047-multilingual-documentation.md) | Cross-cutting |
| US-048 | [Contribute and Review Translations](../user-stories/US-048-translation-workflow.md) | Cross-cutting |
| US-049 | [Select and Resolve Interface Languages](../user-stories/US-049-interface-localization.md) | Cross-cutting |
| US-050 | [Format Payment Data Without Losing Precision](../user-stories/US-050-localized-payment-formatting.md) | Cross-cutting |
| US-051 | [Support Right-to-Left and Accessible Interfaces](../user-stories/US-051-rtl-accessibility.md) | Cross-cutting |

## 9. Dependencies

Documentation track has no runtime prerequisite and can begin in Sprint 0. Domain amounts/identifiers depend on EP-01; wire invariants on EP-05/06. UI work is coordinated with post-MVP EP-07/08. EP-09 adapters use the same canonical contract. Translation completion is not a core release gate; safety tests for any advertised localized capability are required.

## 10. Security & Privacy

No localization of wire identifiers, signed messages or financial arithmetic. Strict locale input and validated canonical copy/QR, bidi isolation, safe escaping, private preferences and diagnostics. Do not send sensitive payment information to third-party translation services. Security warnings are reviewed, never omitted.

## 11. Risks & Open Questions

- Volunteer availability and stale translations; track coverage rather than promise completeness.
- Regional numeric ambiguity and right-to-left visual spoofing; exact formatting and validation tests required.
- Choose localization library, UI stack, document revision convention, numeric grammar and native reviewer model by ADR or reviewed PR.
- Confirm accessibility/browser matrix and GitHub Markdown RTL behavior; no unsupported compliance claim.

## 12. Acceptance Criteria

- [ ] Canonical documentation convention and eight-locale index/fallback reviewed.
- [ ] Community translation workflow detects structural drift and tracks source freshness.
- [ ] Future localized interfaces preserve exact financial and API contracts and critical warning fallback.
- [ ] Advertised RTL/accessibility support passes representative browser, assistive and native language review.
- [ ] Core release gating is independent of optional translation coverage.

## 13. Definition of Done

- [ ] Documentation workflow and tests implemented and reviewed.
- [ ] Locale catalogs and UI tests implemented alongside relevant UI epics, not claimed complete beforehand.
- [ ] Exact format/parse, copy/QR, byte-stability and bidi negative tests pass for each advertised locale.
- [ ] Translation coverage and known limitations published; native and technical reviewers approve supported content.
- [ ] CI, documentation and architecture references aligned.

## 14. Diagrams

![Internationalization and localization flow](../../assets/diagrams/architecture/internationalization-localization.svg)

[Editable Excalidraw source](../../assets/diagrams/architecture/internationalization-localization.excalidraw)

## 15. References

- [Roadmap](../ROADMAP.md)
- [Glossary](../GLOSSARY.md)
- [Translation guidelines](../../TRANSLATIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)
- [Unicode CLDR numbers](https://unicode.org/reports/tr35/tr35-numbers.html)
- [W3C bidi examples](https://www.w3.org/International/articles/inline-bidi-markup/bidi_examples.html)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
