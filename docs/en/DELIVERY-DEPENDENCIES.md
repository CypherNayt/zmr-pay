# ZMR Pay — Delivery Dependencies

Status: proposed execution plan. The source stories have related dependencies, not all hard completion prerequisites. This plan groups cyclic contracts and separates contract readiness, implementation and release evidence. It does not replace requirements or the roadmap.

## 1. Phase gates

| Phase | Stories / slices | Entry dependency | Exit evidence |
|---|---|---|---|
| Sprint 0 | ADR review, US-047/048 docs track | Current repo, canonical docs | ADR queue, first story ready, tooling/CI plan |
| Domain core v0.1.0 | US-001–003 | Amount and protocol identity decisions | Exact unit/checked arithmetic, validated address and deposit identity fixtures |
| Invoice core v0.1.0 | US-007 policy; US-004/005/006 | Domain types; expiry, allocation and repository ports | In-memory domain/application tests; durable reservation/persistence deferred explicitly, not claimed |
| Wallet contracts v0.2.0 | US-015/016/017 | Verified RPC identity, network, watch-only; invoice/provider and observation ports | Authenticated private RPC and scan evidence validated; start US-043 |
| Payment engine v0.2.0 | US-008/009/010/011/012/013/014 and US-018 | Wallet contracts, scoped deposits and invoice policy | Atomic processing, restart/reorg, current evidence, exact totals; required US-042 slices integrated |
| Developer alpha v0.3.0 | US-021/022 with US-019/020; US-023–026 | Invoice/payment contracts and durable observation | Authenticated API, signed delivery, durable outbox and retry, scoped receiver fixtures; no real funds |
| Self-hosted beta v0.4.0 | US-041–046, integrating earlier slices | Prior capabilities and approved storage/secrets | Actual tested installation, restore, migration, health, private transport; no real funds |
| Stable MVP v1.0.0 | All 32 MVP stories + production gates | Actual Mainnet-compatible Orchard, recovery, security and reproducibility evidence | All MVP requirements pass; no unresolved release-blocking findings |
| Post-MVP v1.x | US-027–034 then US-035–040, optional tracks | Stable core and new scoped API/checkout contracts | Feature-specific compatibility tests and approvals |
| Continuous | US-047/048 now; US-049/050/051 alongside UI | Documentation track independent; UI track depends on actual UI | Coverage honest; no optional all-language gate; shipped locales meet safety |

## 2. Contract bundles (not strict completion cycles)

| Bundle | Story IDs | Start with | Coordinate as one vertical slice |
|---|---|---|---|
| A — Money and identity | 001, 002, 003 | Exact monetary type; decoder/identity fixtures | Network and atomic units cannot be invented from UI |
| B — Invoice and allocation | 004, 005, 006, 007 | Expiry policy, address provider, repository/idempotency contract | Creation → allocation → retrieve; real RPC/persistence later |
| C — Wallet and observation | 015, 016, 017, 018 | Typed RPC interface, verified scope and evidence contract | Observation paging and reconciliation with D |
| D — Settlement and journal | 008–014, 018, 042 | Identity, snapshot, atomic commit ports | Ingest → deduplicate → calculate → refresh → correct, then restart |
| E — API | 019–022, 043 | Auth scope and shared schema fixtures | Authorized create/retrieve and OpenAPI validation |
| F — Events | 023–026, 042, 043 | Stable event identity/version and raw signature fixtures | Atomic outbox → sign → retry → receiver reconciliation |
| G — Operations | 041–046 | Deployment profile, storage and secret foundations early | Recovery, health, migration and compatibility gates |
| H — Merchant UI | 027–030, 049–051 | New scoped list/aggregate/diagnostic contracts | Merchant session, exact format, accessible views |
| I — Customer UI | 031–034, 049–051 | Scoped checkout grant contract and validated address | Safe instructions, progress, exceptions; optional locale fallback |
| J — External integrations | 035–040 | Shared merchant order contract, stable API/webhook | Plugins/SDKs as separate reviewed streams; ZecMail spike only |
| K — Docs community | 047, 048 | Canonical English paths/IDs | Translation review, staleness and coverage; parallel |

## 3. Cross-cutting implementation slices

- US-042-A: define schema constraints and transaction/storage ports during v0.1 design; in-memory adapter demonstrates domain, not durable recovery.
- US-042-B: real persistence for allocation reservation/idempotency, immutable mapping, deposits, revisions, observation checkpoint and event outbox when corresponding v0.2 integrations require it; validate crashes and retries.
- US-042-C: credentials, subscription generations, delivery lease/fencing, acknowledgment and retry intent for v0.3. No exactly-once external HTTP guarantee.
- US-043-A: private RPC credentials, wallet watch-only boundary and redaction before wallet integration. 
- US-043-B: merchant API verifiers, webhook key handling, outbound policy, access control before exposed alpha.
- US-041/044/045/046: start operational design when storage chosen; complete real deployment, health, backup/restore and migration drills for beta. Restore remains isolated until reconciliation.
- US-049/050/051: design exact presentation contracts early; acceptance requires actual future UI, per advertised locale. Do not introduce localization into wire/domain.

These suffixes are proposed implementation tasks within existing story IDs, not new canonical User Stories.

## 4. Visual dependency map

![Release dependencies](../assets/diagrams/development/delivery-dependencies.svg)

[Editable Excalidraw source](../assets/diagrams/development/delivery-dependencies.excalidraw)

Arrows show inter-phase progression only, not that every story must be closed before its neighbors start. EP-03/04 are coordinated; storage and secrets start before EP-10 exit. No cycle implied by cross-cutting work. The roadmap remains authoritative.

## 5. First ready-for-review sprint slice

Start with US-001. Before coding approve monetary bounds and decimal grammar; if protocol maximum remains uncertain, explicitly limit the pure representational tests and do not claim protocol validation. Write failing deterministic tests, implement private checked exact amount type, refactor, run formatting/lint/tests and review. No wallet access, database, HTTP framework or UI is required for this first story.

Then US-002 and US-003 with protocol-compatible fixture and decoder evidence; coordinate US-007 and US-004/005/006 ports afterwards. Avoid unapproved dependencies, speculative major architecture and premature production deployment.
