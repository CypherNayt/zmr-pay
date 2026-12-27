# ZMR Pay — Sprint 0 Backlog Audit

Status: proposed review findings; no source stories edited. Scope: the 51 English canonical User Story files and 11 Epic files saved in the project documentation collection, plus the established release roadmap. These are not a checkout of the maintainer's current local Git branch. Check the actual branch before merging. This is specification review, not runtime verification, a security certification, or proof of implementation.

## 1. Inventory and structural checks

| Check | Result |
|---|---|
| Epic IDs EP-01 through EP-11 | 11 present, unique |
| Story IDs US-001 through US-051 | 51 present, unique |
| Story/Epic metadata and numbered sections | All 62 documents have 15 numbered sections; IDs match filenames |
| Acceptance criteria | 235 story criteria; each ID appears in its own BDD section |
| Epic story index | All 51 stories listed with the expected epic |
| Markdown links targeting other Epic or Story filenames | Targets found in this collection |
| Status | All story entries proposed |
| Scope distribution | 32 MVP; 14 post-MVP; 5 cross-cutting |

BDD checks establish textual references, not executable tests or semantic equivalence. Links to other files, actual diagram paths, ADR files, Git conventions, translation guidelines, and actual local repository content still need repository verification. No CI or wallet integration suite was run.

## 2. Findings and actions

Severity: P0 = production release blocker; P1 = resolve before relevant implementation/integration; P2 = documentation or later capability. Several are known open questions, not evidence of a current defect.

| ID | Priority | Evidence / issue | Proposed resolution | Gate |
|---|---|---|---|---|
| AUD-01 | P0 | [US-002](user-stories/US-002-payment-address.md), [US-005](user-stories/US-005-unique-payment-address.md), [US-016](user-stories/US-016-watch-only-wallet.md): Regtest successful deposit was Sapling, while production requires Orchard; decoder, identity and RPC mutation evidence remain open. | Validate actual supported wallet/node version, receiver/network validation, watch-only provenance, Orchard allocation/payment fixtures. Record real Mainnet-compatible Orchard E2E; do not use real funds in alpha/beta. | v0.2.0 evidence track; v1.0.0 hard gate |
| AUD-02 | P1 | [US-001](user-stories/US-001-monetary-amount.md): proposed private u64 is not protocol maximum; grammar open. | Approve exact amount bounds, zero rules, decimal grammar and checked sums; API/DB/SDK use compatible types, distinguish domain representable maximum from valid protocol limit. | Before US-001 approval |
| AUD-03 | P1 | US-004/005/007 mutually reference creation, allocation and expiry; US-009/012/013/018 also reference one another. | Treat shared contracts as co-development bundles, not literal story completion cycles. Sequence ports, fixtures, transaction boundary and concrete adapters per dependency plan. | Before implementation slices |
| AUD-04 | P0 | US-004/005/013/018 require durable reservation, unique identity and atomic checkpoint prior to US-042's v0.4.0 milestone; US-023/025 require persistent delivery. | Implement storage slices early under US-042: reservation/idempotency and mapping; evidence/cursor/revision/outbox transaction; lease/retry and credential persistence. No durable claim from in-memory adapter. | Before corresponding durable acceptance; v1.0.0 |
| AUD-05 | P0 | [US-015](user-stories/US-015-wallet-rpc-client.md), US-016/017/018: actual allocation RPC, wallet identity and pagination/cursor/finality/scan contract not fully established. Existing proof reads list_deposits at minconf 21; it does not demonstrate minconf=1 pagination, old-deposit refresh or reorg. | Capture versioned sanitized RPC fixtures and fault/restart/reorg experiments; do not invent method names or trust a cursor across filters. Validate watch-only binding and canonical evidence. | Before real payment-engine integration |
| AUD-06 | P0 | [US-009](user-stories/US-009-track-confirmations.md), [US-014](user-stories/US-014-late-payment.md): 21 is a test policy, not irreversible finality; block timestamp proxy and policy not approved. | Approve threshold and freshness policy, exact timestamp/expiry boundary, unknown late review and reorg correction semantics. Keep settlement, expiration, freshness, timing and review distinct. | Before policy freeze; production gate |
| AUD-07 | P1 | US-019/020/021/022 define related API contracts; US-023/024/025/026 define corresponding event and receiver flows. Treating every reference as strict prerequisite creates cycles. | Design shared wire fixtures and auth/event contracts first; implement authorized routes, then sign/deliver and consume with durable journal. Freeze compatibility after tests, not before. | v0.3.0 |
| AUD-08 | P0 | US-021/024/025 rely on protected secrets and outbound security, nominally EP-10. | Start US-043 secret and network-boundary slices while building wallet/API/webhook components. Review auth verifier, revocation, webhook SSRF/redirect/DNS handling, trusted proxy and redaction before any exposed deployment. | Before exposed alpha; production gate |
| AUD-09 | P0 | US-041/042/045/046 mutually refer to deployment, storage, backup and migration. Old restore may omit merchant terms or external effects. | Verify coordinated wallet/DB backup and isolated restore; reconcile unknown allocations, old revocations/events, downstream effects; no blind replay or dual active instance; run actual recovery and migration drills. | v0.4.0 beta exit, v1.0.0 |
| AUD-10 | P1 | US-032 scopes MVP-of-checkout QR to exact address only; US-050 AC-03 wording can imply a QR containing amount/network and refers to payment URI/QR generally. | Clarify US-050: address-only QR is byte-identical across locales; copy canonical amount and network separately; amount-bearing URI/QR only after validated new profile. No automatic deep link. | Before UI contract review |
| AUD-11 | P1 | US-027/030 need new scoped aggregate/diagnostic contracts, US-031 a new checkout capability, US-035 needs grant issuance/recovery. | Track API extensions explicitly as sub-tasks/ADRs within owning stories, including ownership, expiry/revocation and idempotency; do not assume EP-05 already provides them. | Before corresponding v1.x implementation |
| AUD-12 | P2 | US-036/037 native ZMR platform precision and version compatibility are unverified; US-040 depends on external upstream review. | Stage feasibility and version/precision tests before plugin commitment, leave unsafe/unsupported native currency unavailable. Keep ZecMail as a spike only; no external maintainer commitment assumed. | v1.x |
| AUD-13 | P2 | US-047–051 have malformed bold markup in the first user-story line (opening ** without the intended closing marker). | Correct formatting in a docs-only PR without changing IDs or semantics. Verify actual Git versions before editing. | Sprint 0 docs cleanup |
| AUD-14 | P1 | Named ADR references ADR-0003, 0004, 0007, 0008, 0009, 0011, 0012 are proposed references; existence/approval not established in audit of Epic/Story collection. | Inventory existing ADRs, reuse matching decisions or draft missing ones. Resolve relevant blockers; do not overwrite approved ADRs or assume their numbering. | Sprint 0 then per-slice |
| AUD-15 | P2 | Optional translations differ from release readiness; localized UI depends on dashboard and checkout not shipping in core MVP. | Keep docs contribution parallel. Gate shipped locale on exact amount, fallback and RTL tests; do not promise eight implemented locales. | Sprint 0 and v1.x |

## 3. Decision queue before first code

1. Confirm US-001 exact unit and validated range; agree decimal grammar and checked operations. Avoid floating point.
2. Inventory ADRs and define simple domain/API boundaries (no dependency-heavy workspace architecture chosen yet).
3. Confirm repository tree, Rust toolchain, CI availability and actual Git conventions. Do not copy secrets into fixture files.
4. Proceed with US-001 failing unit tests, then implementation and refactor. US-002/003 can follow with protocol evidence; a blocker on actual address or deposit decoding does not prevent pure monetary test work.
5. Keep wallet experiments isolated in Regtest; production release explicitly remains gated.

See [backlog](BACKLOG.md) and [delivery dependencies](DELIVERY-DEPENDENCIES.md). All actions are proposals pending maintainer review.
