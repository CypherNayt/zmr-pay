---
id: US-047
epic: EP-11
title: Maintain Multilingual Documentation
status: proposed
priority: cross-cutting
milestone: continuous
language: en
source_version: 1
---

# US-047 — Maintain Multilingual Documentation

## 1. User Story

**As a reader,  
**I want** to discover reliable project documentation in my language,  
**So that** I can understand the requirements and contribute without relying exclusively on English.

## 2. Context

English is the canonical source under docs/en. The roadmap identifies seven additional documentation locales: fr, de, it, es, zh-CN, ru and ar. The repository already has locale directories; translation availability is separate from implementation and release readiness. Do not fork the project or create long-lived language branches.

## 3. Scope

Keep the same relative structure for canonical and translated Markdown: vision, glossary, roadmap, architecture, epics and user stories as available. Preserve existing file names, stable IDs, section structure, acceptance criteria IDs, links and diagram references. Locale directory paths are en, fr, de, it, es, zh-CN, ru and ar; use Simplified Chinese in zh-CN and standard written Arabic in ar. Actual UI language/region support may differ from documentation. Preserve English source metadata; localized copies carry original language-independent story ID, locale, source version and reviewed source revision. A translation-only change never creates a new business story or changes the implementation status.

Maintain a language index with explicit availability and review freshness (missing/draft/reviewed/stale). Missing translations link visibly to the English original, not to empty or misleading pages. A source change invalidates affected reviewed translations until re-reviewed; no silent claim of parity. Preserve code fences, commands, monetary values, identifiers, protocol fields, paths and literals. Shared architecture diagrams remain canonical by default; optional translated labels must preserve model and keep corresponding SVG and editable Excalidraw source aligned. Update the existing docs/TRANSLATIONS.md via a reviewed PR once its current local contents are available; this story does not overwrite that file.

## 4. Out of Scope

Translating the entire backlog in this story, per-language releases, automatic synchronization that overwrites contributions, new localized protocol vocabulary.

## 5. Business Rules

- BR-01: English governs normative requirements; inconsistencies are resolved against the canonical approved source.
- BR-02: Every locale copy maps to one canonical document and the same requirement IDs.
- BR-03: Review freshness is separate from the source story implementation status.
- BR-04: Missing or stale translations are labeled; provide the canonical link.
- BR-05: No requirement to complete all translations before a core release.

## 6. Domain Model

DocumentationLocale, CanonicalDocumentId, SourceRevision, TranslationRecord, TranslationCoverage, ReviewStatus.

### Invariants

- INV-01: A translated story never changes a canonical ID or creates a duplicate requirement.
- INV-02: Reviewed implies matching reviewed source revision; stale is not reviewed-current.
- INV-03: Commands, examples and consensus/API values retain original meaning.

## 7. Acceptance Criteria

- [ ] AC-01: The documentation index shows all eight target locales with honest coverage and working fallback links.
- [ ] AC-02: Translated copies preserve stable IDs, criterion IDs, source version, code literals and canonical links.
- [ ] AC-03: Source revision changes mark affected translations stale until review; unchanged copies are not silently marked current.
- [ ] AC-04: Missing translations do not produce broken navigation, fake placeholders or blocked core releases.
- [ ] AC-05: Locale-specific diagrams, when provided, have matching editable source and rendered SVG with equivalent architecture semantics.

## 8. BDD Scenarios

```gherkin
Feature: Multilingual documentation
  Scenario: Find documentation (AC-01)
    Given a reader opens the language index
    When they select an available locale
    Then the index presents reviewed and unavailable documents accurately
  Scenario: Stable translated requirement (AC-02)
    Given an English story has a stable ID and acceptance criteria
    When a localized copy is reviewed
    Then the identifiers, code and canonical source link match
  Scenario: Source changes (AC-03)
    Given a reviewed translation records its source revision
    When the English requirement changes
    Then the translation is marked stale until reviewed again
  Scenario: Missing translation (AC-04)
    Given a target locale lacks a story
    When a reader navigates to it
    Then the index links to the English original and labels the translation unavailable
  Scenario: Localized architecture diagram (AC-05)
    Given a contributor localizes diagram labels
    When the diagram is reviewed
    Then its SVG and Excalidraw source agree with the canonical architecture
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Static | Locale paths, IDs, canonical links and metadata | AC-01–04 |
| Review | Translation semantic parity and diagram parity | AC-02,05 |
| CI fixture | Stale and missing coverage detection | AC-03–04 |

## 10. Implementation Tasks

- [ ] Inventory canonical docs and existing translations; review docs/TRANSLATIONS.md and preserve established paths.
- [ ] Define metadata and coverage index convention with fixture docs.
- [ ] Build non-destructive link, identifier and source-revision checks.
- [ ] Document diagram localization workflow and fallback behavior.

## 11. Security & Privacy

No real addresses, keys, private memos or merchant data in translated examples. Treat altered commands or security language as review blockers. Paths must stay inside documentation root; validate generated links.

## 12. Dependencies

Roadmap, Vision, Glossary and existing contribution rules; no runtime dependency.

## 13. Open Questions

Confirm source revision representation (document content hash or source commit plus version), existing metadata convention and which introductory docs are translated first.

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
- [Translation guidelines](../../TRANSLATIONS.md)
