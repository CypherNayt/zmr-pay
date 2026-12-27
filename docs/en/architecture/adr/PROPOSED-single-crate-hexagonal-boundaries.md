# Proposed ADR — Single crate and hexagonal boundaries

Status: proposed (Sprint 0; assign an ADR number after inspecting the existing ADR directory).

## Context

ZMR Pay is a non-custodial Rust gateway with a new Rust developer as maintainer. The initial core (EP-01 and EP-02) needs exact value objects and invoice behavior, not a network framework, database or production deployment. Existing Cargo project and licenses remain intact.

## Decision

Start with one Cargo package containing a library target (`src/lib.rs`) and existing binary target (`src/main.rs`). For package name `zmr-pay`, Rust imports the library as `zmr_pay`. Keep edition and toolchain metadata from the existing project. Do not select database, async runtime, REST framework, serialization or special test runner until the relevant decision is ready.

Use module boundaries as capabilities appear:

- `domain`: value objects, entities, invariants, domain events and pure calculations. No driver, HTTP, wallet, clock or database I/O. No floating-point money.
- `application`: use cases and ports; orchestration uses injected adapters and clock/evidence, not direct infrastructure calls. Add after the first real orchestration requirements.
- `adapters`: implementations of ports (in-memory, wallet RPC, storage, delivery and web entry as needed). Validate external input before it becomes trusted domain evidence.
- `main.rs`: composition root, never the canonical home of business rules.
- `tests/`: public library/application integration tests as needed; unit tests near implementation; use Gherkin acceptance scenarios as test specifications before introducing a BDD runner.

Dependencies point inward: application uses domain; adapters use application/domain contracts; executable composes them. Domain may use standard Rust types and reviewed pure protocol codecs behind suitable boundaries, not adapter modules. This is a review convention in a single crate, not compiler-enforced crate isolation. Public APIs stay minimal; use private fields and validated constructors.

The initial source addition is only the library and domain root; later modules are deliberately not created empty. Forbid unsafe code in our library crate; this does not assert that external dependencies contain no unsafe code or that application code is secure.

## Alternatives

- Multi-crate workspace immediately: stronger compile-time dependency isolation, independently testable packages, but extra manifests, dependency management and complexity for the first iteration. Reconsider when meaningful independent components exist.
- Everything in main.rs: fastest demo, but couples payment rules to I/O and makes unit/integration testing and contributions harder.
- Full framework scaffolding: premature before core boundaries and protocol decisions are validated.

## Consequences

- Tests can exercise payment rules without Zecnero binaries, network or database.
- US-001 can start with checked atomic arithmetic; protocol maximum/decimal grammar require reviewed decisions, and no representational maximum is claimed as consensus maximum.
- US-002/003 need protocol-compatible address/identity evidence; EP-02 adds use-case ports and in-memory adapter.
- A single crate cannot by itself enforce architectural dependency direction. Document it, review imports and split workspace only if needed.
- No production payment handling, custody, actual wallet connectivity or release readiness is delivered by this scaffold.
- Existing main.rs, Cargo.toml, Cargo.lock, licenses and docs are not replaced.

## Validation

From the existing Cargo project, confirm package name, run `cargo fmt --all -- --check`, `cargo check --all-targets --locked`, `cargo clippy --all-targets --locked -- -D warnings`, and `cargo test --locked`. The latter may report zero tests until US-001; that is expected, not a validated domain. The local maintainer must run these because this delivery environment has no Rust toolchain.

## Related

[Delivery dependencies](../../DELIVERY-DEPENDENCIES.md) · [US-001](../../user-stories/US-001-monetary-amount.md) · [Backlog](../../BACKLOG.md)

## Diagram

![Initial Rust architecture](../../../assets/diagrams/architecture/rust-foundation.svg)

[Editable Excalidraw source](../../../assets/diagrams/architecture/rust-foundation.excalidraw)
