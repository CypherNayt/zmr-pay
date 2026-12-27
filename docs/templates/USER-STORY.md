---
id: US-XXX
epic: EP-XX
title: "<Short title>"
status: proposed
priority: MVP
milestone: TBD
language: en
source_version: 1
---

# US-XXX — <Title>

## 1. User Story

**As a** <actor>,  
**I want** <capability>,  
**So that** <business benefit>.

## 2. Context

Explain the problem and why this capability matters. Use the canonical domain vocabulary.

## 3. Scope

- <Included behavior>

## 4. Out of Scope

- <Excluded behavior>

## 5. Business Rules

- BR-01: <Verifiable business rule>

## 6. Domain Model

Identify relevant entities, value objects, aggregates, domain events and ports where applicable. Do not introduce abstractions without a demonstrated need.

### Invariants

- INV-01: <Condition that must always hold>

## 7. Acceptance Criteria

- [ ] AC-01: <Observable, measurable outcome>

## 8. BDD Scenarios

```gherkin
Feature: <Capability>

  Scenario: <Expected behavior>
    Given <initial context>
    When <action>
    Then <observable outcome>
```

Map scenarios to acceptance criteria. Include failure cases and boundary conditions where relevant.

## 9. Test Strategy

| Test level | Behavior | Acceptance criteria |
|---|---|---|
| Unit | <Domain behavior> | AC-01 |
| Integration | <Adapter or persistence behavior, if applicable> | TBD |
| End-to-end | <Regtest or Testnet flow, if applicable> | TBD |

Use Red–Green–Refactor for applicable code changes. Gherkin specifications need not require a separate execution framework.

## 10. Implementation Tasks

- [ ] Write failing tests for the agreed behavior.
- [ ] Implement the minimum behavior required.
- [ ] Refactor while keeping tests green.
- [ ] Update documentation and relevant diagrams.

Adapt tasks to the story; documentation-only stories need not follow code-specific steps.

## 11. Security & Privacy

Describe trust boundaries, sensitive data, failure modes and mitigations. Never include real secrets or spending keys in examples, fixtures or logs.

## 12. Dependencies

- Stories: <US identifiers or None>
- Epics: <EP identifiers or None>
- ADRs: <ADR identifiers or None>
- External dependencies: <Details or None>

## 13. Open Questions

- <Unresolved decision, owner or validation needed>

Resolve blocking questions before implementation. Record significant architecture decisions in ADRs.

## 14. Definition of Done

- [ ] Acceptance criteria satisfied.
- [ ] Relevant business invariants and failure cases tested.
- [ ] Applicable formatting, lint and test checks pass.
- [ ] Security and privacy implications reviewed.
- [ ] Documentation and diagrams updated where necessary.
- [ ] Pull request reviewed and merged according to project conventions.

## 15. References

- [Domain glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)

These relative links assume the completed story is stored in `docs/en/user-stories/`.

### Diagrams (optional)

<!-- Add an SVG preview and a link to its editable Excalidraw source under docs/assets/diagrams. Update both together. -->
