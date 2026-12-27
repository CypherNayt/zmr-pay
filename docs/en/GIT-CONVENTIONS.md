# ZMR Pay — Git Conventions

## 1. Purpose

Maintain a readable, traceable and collaborative history. English is the canonical language for branch names, commits and pull requests.

## 2. GitHub Flow

`main` is the integration branch. Create short-lived branches from an up-to-date `main`, open a pull request, obtain review and passing checks, then merge and delete the branch. Do not push directly to `main` once branch protection is configured. No permanent `develop` or language branches are required.

![GitHub Flow](../assets/diagrams/development/git-workflow.svg)

[Editable Excalidraw source](../assets/diagrams/development/git-workflow.excalidraw)

## 3. Branch naming

Use `<type>/<US-ID>-<short-description>` for story work, `i18n/<locale>/<US-ID>` for translations, and `<type>/S0-<description>` for foundation work. Existing `docs/initial-structure` is an accepted bootstrap exception.

Examples: `feat/US-001-monetary-amount`, `fix/US-012-reorg-handling`, `i18n/ar/US-001`, `ci/S0-quality-checks`.

## 4. Commit messages

Use `type(scope): [reference] description`, following Conventional Commits with a project-specific reference. Use an imperative English description, preferably concise. Add a body explaining why when necessary. Use `!` and a `BREAKING CHANGE:` footer for breaking changes as appropriate.

| Type | Purpose |
|---|---|
| feat | New capability |
| fix | Bug correction |
| docs | Documentation |
| test | Tests |
| refactor | Internal restructuring |
| perf | Performance improvement |
| style | Formatting only |
| chore | Maintenance |
| build | Build system or dependencies |
| ci | Continuous integration |
| revert | Revert a change |

Examples:

- `feat(domain): [US-001] implement monetary amount`
- `docs(i18n): [US-001] translate into Arabic`
- `ci(quality): [S0] configure Rust quality checks`

Story IDs are independent of GitHub issue numbers. Use `S0` for bootstrap work; use `GH-123` for issue-only work without a story. Keep commits focused and avoid unrelated changes. Do not rewrite shared history.

## 5. Signed commits

Contributors should sign commits using a supported signing key. Maintainers should configure signature verification and protected branches when available. Never commit private keys, wallet seeds, RPC cookies or tokens.

```bash
git commit -S -m "feat(domain): [US-001] implement monetary amount"
git log -1 --show-signature
```

## 6. TDD workflow

![TDD cycle](../assets/diagrams/development/tdd-cycle.svg)

[Editable Excalidraw source](../assets/diagrams/development/tdd-cycle.excalidraw)

1. RED: write a failing test for a specific behavior.
2. GREEN: implement the minimum necessary behavior.
3. REFACTOR: improve structure while keeping tests green.

Intermediate failing commits may exist on feature branches; the final PR must pass checks. If preserving every commit, prefer a history that remains buildable where practical.

## 7. Pull requests

Reference the story and related issue, explain the change, list tests and security implications, and update relevant documentation. Use `Closes #123` only when the PR actually resolves that issue. Request review; address feedback and rerun checks. Do not merge failing or unreviewed changes except documented bootstrap exceptions.

## 8. Local quality checks

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

These are initial checks; CI and feature-matrix requirements will evolve. Do not use real funds or production credentials in tests.

## 9. Merge and release policy

Prefer merge commits for reviewed story branches to preserve signed individual commits and TDD history. Maintainers may document exceptions. Release tags should follow Semantic Versioning and be signed. Breaking changes and release notes must be documented. Branch protection and automated checks are planned, not assumed active.

## 10. Documentation and translations

Keep diagram sources (`.excalidraw`) and SVG exports in the same commit. Use English canonical documentation and preserve story IDs across locales. Translation branches are temporary and merge into `main`.
