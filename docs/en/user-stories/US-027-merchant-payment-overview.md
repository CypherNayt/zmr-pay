---
id: US-027
epic: EP-07
title: View Merchant Payment Overview
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# US-027 — View Merchant Payment Overview

## 1. User Story

**As a** merchant,  
**I want** to view an accurate summary of my invoices and payment activity,  
**So that** I can understand which invoices need attention without analyzing wallet output.

## 2. Context

The dashboard is a presentation adapter over merchant-scoped application services. EP-05 currently specifies only invoice creation and single retrieval; overview, list and aggregate queries are additional post-MVP contracts, not existing routes. Financial settlement, expiry and observation status remain separate.

## 3. Scope

Proposed Overview screen: merchant/network context, last successful observation time, current/stale/unavailable state, four summary cards (invoice count, received amount, confirmed amount, review-required count), recent invoices, and navigation to Invoices, Activity and Integrations/Health. Use a time filter on invoice creation (UTC instants interpreted in a displayed configured time zone; half-open [from,to) range); totals are current/latest-known canonical invoice-attributed amounts for that creation cohort, not cash flow over the selected interval, gross wallet balances, profit, revenue or withdrawable funds. Label them accordingly. Count each invoice once; status buckets are mutually exclusive settlement states; expired/review may overlap.

For every aggregate response, use a merchant/network-scoped coherent read snapshot: include total counts, exact decimal strings, snapshot/revision evidence, query bounds and observation freshness/coverage. If any relevant coverage is incomplete, do not claim current aggregate; show explicitly historical totals only if a coherent snapshot exists, otherwise unavailable. No data and zero differ. An intentionally empty verified cohort may return zero. The first release uses bounded pagination, explicit refresh and optional bounded background polling; no WebSocket requirement.

Proposed wireframe reference: [dashboard diagram](../../assets/diagrams/architecture/merchant-dashboard.svg). The mock values are synthetic.

## 4. Out of Scope

Wallet balance/withdrawal figures, fiat valuation, cash-flow accounting, analytics warehouse, public rankings, customer checkout, direct wallet queries, arbitrary cross-merchant totals.

## 5. Business Rules

- BR-01: Every request is authorized and scoped by merchant and network on server; query only through application read ports. No secrets or merchant API keys in browser storage or bundled JavaScript.
- BR-02: Summary and rows derive from one coherent server snapshot for shared filters. Do not combine cached rows with fresh totals as if the same revision; expose as-of time and coverage.
- BR-03: Aggregate checked atomic amounts in backend; format exactly as ZMR with up to 8 decimals without floating point or unsafe JavaScript Number conversion.
- BR-04: The time selector uses invoice creation cohort semantics and an explicit zone. Changing range or network cancels/ignores superseded requests. Empty verified results are distinct from loading, unavailable and incomplete results.
- BR-05: Observation availability and review flags remain independent of settlement. Historical Paid is visually identified as historical; do not color stale data as currently settled.
- BR-06: Target WCAG 2.2 AA: keyboard-accessible navigation, semantic headings/table, visible focus, sufficient contrast, status text not color alone, responsive layout and announcements for relevant asynchronous changes.

## 6. Domain Model

Proposed MerchantOverviewQuery, MerchantOverviewView, InvoiceCohortFilter, paginated InvoiceListItem and ObservationCoverage. InvoiceRepository/query ports return scoped snapshots; frontend maps DTOs and formats money.

### Invariants

- INV-01: A summary never includes another merchant/network.
- INV-02: No incorrect current total from incomplete evidence.
- INV-03: Presentation does not calculate settlement or mutate invoice accounting.

## 7. Acceptance Criteria

- [ ] AC-01: Authorized merchant sees exact aggregate amounts and counts, recent invoices, network and as-of/coverage indicators from one consistent response.
- [ ] AC-02: Changing a time range selects the documented invoice creation cohort; zero/empty, loading, errors, and unavailable data are visibly distinct.
- [ ] AC-03: Partial/stale observation displays historical or unavailable data; no current green Paid claim or fabricated zero.
- [ ] AC-04: Unauthorized/foreign merchant data cannot appear, including after logout, account context switch or late in-flight response.
- [ ] AC-05: Keyboard-only and responsive interactions support navigation, filter, refresh and invoice opening; statuses have text and accessible labels.

## 8. BDD Scenarios

```gherkin
Feature: View merchant payment overview

  Scenario: Coherent overview (AC-01)
    Given merchant A owns two invoices in the selected network and period
    And their expected confirmed and received totals are committed in one snapshot
    When A opens Overview
    Then counts and amounts match that snapshot exactly
    And the network and last successful observation are shown

  Scenario: Filter invoice creation cohort (AC-02)
    Given an invoice is created exactly at the exclusive end of the range
    When the merchant applies the time filter
    Then that invoice is excluded
    And a verified empty cohort shows an empty state and zero totals

  Scenario: Unavailable observation (AC-03)
    Given a last coherent aggregate has stale observation evidence
    When the overview loads
    Then its totals are labeled historical
    And the interface does not claim current settlement
    Given no coherent aggregate is available
    Then totals are shown as unavailable rather than zero

  Scenario: Stale response after context switch (AC-04)
    Given a request was started in merchant A's authenticated context
    When the session changes to merchant B before the response arrives
    Then A's response and cached data are discarded
    And only B's authorized context can be displayed

  Scenario: Accessible navigation (AC-05)
    Given a merchant uses keyboard navigation and a narrow viewport
    When they choose a date filter and open an invoice
    Then focus is visible and the operation is usable without a mouse
    And settlement and freshness statuses are conveyed by text
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | DTO validation, exact formatting, range and display state mapping | AC-01–03 |
| Application | Scoped checked aggregate and coherent snapshot query | AC-01–04 |
| UI integration | Filter races, authorization context reset, loading/error/empty | AC-02–04 |
| Accessibility/E2E | Keyboard, screen reader, responsive UI, scoped merchant fixture | AC-01, AC-05 |

## 10. Implementation Tasks

- [ ] Approve cohort semantics, metrics, labels and query extension ADR.
- [ ] Write read query and UI state tests before implementation.
- [ ] Build Overview with shared exact amount formatter and accessible status components.
- [ ] Review narrow viewport and keyboard flows, test cross-context and late responses.

## 11. Security & Privacy

Payment totals are private merchant data. Use a private authenticated context and server-scoped queries; no third-party analytics, remote images/fonts or raw invoice data sent to external services by default. Prevent cache leakage and redact logs. Proposed browser auth boundary: same-origin backend-for-frontend (BFF) or server-rendered app with secure server-managed session; see EP-07 shared requirements.

## 12. Dependencies

US-001, US-006, US-009, US-012, US-014, US-020, US-021; new merchant aggregate/list read contract and EP-10 durable storage. US-030 health may supplement freshness display.

## 13. Open Questions

Approve merchant session/role design with operator, frontend framework, time zone and metric semantics, snapshot consistency, pagination limits and freshness refresh interval. No existing aggregate endpoint assumed.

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
- [EP-05](../epics/EP-05-rest-api.md)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
