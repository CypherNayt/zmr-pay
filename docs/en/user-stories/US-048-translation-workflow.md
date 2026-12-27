---
id: US-048
epic: EP-11
title: Contribute and Review Translations
status: proposed
priority: cross-cutting
milestone: continuous
language: en
source_version: 1
---

# US-048 — Contribute and Review Translations

## 1. User Story

**As a community translator,  
**I want** a consistent contribution and review process,  
**So that** I can help maintain my language without unintentionally modifying payment requirements.

## 2. Context

The project follows GitHub pull requests and signed commit conventions. Volunteer translators may contribute without Rust expertise; technical reviewers remain necessary for financial, security and API semantics.

## 3. Scope

Use normal short-lived documentation branches targeting the canonical repository branch, e.g. docs/i18n-fr-us-047 (example naming subject to Git conventions). One scoped PR per logical translation set; include canonical document link, source revision, target locale and translator checklist. Link existing user story or translation issue; preserve IDs and do not duplicate feature tickets by language. Require language review and technical semantic review for financial/security/operational instructions. A contributor may use machine assistance as a draft, not as evidence of correctness. Corrections to the English requirement go through separate canonical review with downstream stale marking.

Define a shared terminology glossary for concepts such as invoice, confirmations, final policy, watch-only, viewing key, Orchard, reorganization, atomic unit, custody and webhook. Do not translate code identifiers, command flags, network names or API enum values. Preserve amount and address examples byte-for-byte; do not make unsupported promises such as guaranteed finality, anonymity or recovery. Track ownership optionally, without public personal details beyond contributor choices. Add a PR checklist and CI static checks for source revision, expected IDs, link integrity, placeholder and code parity; allow documented exceptions for intentional localized prose/layout. CI is not a substitute for human review; unreviewed content remains draft. Translation completion is not a requirement for shipping the core.

## 4. Out of Scope

Mandatory automated translation services, translator payments, forcing users to disclose language identity, separate long-lived language branches.

## 5. Business Rules

- BR-01: Use the established Git conventions and signed commits policy; no language forks required.
- BR-02: Translation PRs point to a canonical requirement revision.
- BR-03: Technical meaning and security warnings cannot be weakened by translation.
- BR-04: Automated checks reject structural drift; humans confirm meaning.
- BR-05: Review state is honest; missing language maintainers never imply review approval.

## 6. Domain Model

TranslationTask, TranslationPullRequest, TerminologyEntry, ReviewDecision, ReviewChecklist.

### Invariants

- INV-01: Translators cannot silently alter canonical business behavior.
- INV-02: Machine-generated or unreviewed text is not advertised as reviewed.
- INV-03: No sensitive fixture values are introduced by translation.

## 7. Acceptance Criteria

- [ ] AC-01: A volunteer can find a scoped translation task and submit it using the documented PR workflow.
- [ ] AC-02: Checks detect missing IDs, altered literal fixtures and broken links while allowing normal translated prose.
- [ ] AC-03: Reviewers approve language and technical semantics before marking a translation current.
- [ ] AC-04: A changed canonical source automatically or explicitly invalidates affected reviewed entries without overwriting contributor text.
- [ ] AC-05: A translation-only PR preserves core build/implementation status and does not block unrelated release work.

## 8. BDD Scenarios

```gherkin
Feature: Community translation
  Scenario: Contributor opens a scoped PR (AC-01)
    Given an untranslated canonical story and target locale
    When a contributor follows the workflow
    Then the PR identifies its locale and source revision
  Scenario: Structural drift (AC-02)
    Given a translation changes a command flag or removes an acceptance ID
    When translation checks run
    Then the mismatch is reported
  Scenario: Review payment language (AC-03)
    Given a translated story changes a confirmation warning
    When the reviewer compares canonical meaning
    Then the translation cannot be marked reviewed until the warning is accurate
  Scenario: Canonical update (AC-04)
    Given a reviewed translation in main
    When the English source is revised
    Then the localized copy is tracked as stale without overwriting it
  Scenario: Unfinished locale (AC-05)
    Given an optional locale has open translation tasks
    When a core release is evaluated
    Then translation coverage alone does not block the core release
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Static | PR fixture, literal/ID/link parity | AC-01–02 |
| Human review | Glossary and technical meaning | AC-03 |
| CI integration | Stale state and release independence | AC-04–05 |

## 10. Implementation Tasks

- [ ] Review current CONTRIBUTING.md and translation guidance before proposing changes.
- [ ] Define translator checklist, task labels and review roles.
- [ ] Write static checks and positive/negative translation fixtures.
- [ ] Publish glossary review process and translation contributor onboarding.

## 11. Security & Privacy

Use synthetic examples; do not send private wallet data or repository secrets to translation services. Validate untrusted Markdown links and changes to code blocks; protect automated workflow credentials on fork PRs.

## 12. Dependencies

US-047; established Git and contribution conventions.

## 13. Open Questions

Agree review authority, permitted machine assistance disclosure, handling unavailable native-language reviewers and structural-check exceptions.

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
