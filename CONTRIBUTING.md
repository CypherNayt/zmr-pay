# Contributing to ZMR Pay

Thank you for helping build an open-source, self-hosted, non-custodial payment gateway for Zecnero. Contributions of all experience levels are welcome.

## 1. Getting started

Read the [Vision](docs/en/VISION.md), [Roadmap](docs/en/ROADMAP.md), [Domain Glossary](docs/en/GLOSSARY.md) and [Git Conventions](docs/en/GIT-CONVENTIONS.md). Follow our [Code of Conduct](CODE_OF_CONDUCT.md).

ZMR Pay is in early development and is not ready for production funds.

## 2. Ways to contribute

- Rust development, wallet integration and infrastructure.
- Testing, security research and reproducible bug reports.
- Documentation, domain modeling and Excalidraw diagrams.
- Translation, accessibility, design and community feedback.

## 3. Choose and discuss work

Browse GitHub issues and the versioned User Stories under `docs/en/user-stories/`. Look for `good first issue` or `help wanted` when available. Comment before starting substantial work to avoid duplication. Discuss new features and architectural changes before implementation. Record significant architectural decisions in an ADR.

## 4. Development environment

Install Git and Rust through rustup. Use the toolchain specified by the repository when one is pinned. Fork the repository if you do not have write access, clone your fork and configure the upstream remote.

```bash
git clone https://github.com/<your-username>/zmr-pay.git
cd zmr-pay
git remote add upstream https://github.com/CypherNayt/zmr-pay.git
rustup component add rustfmt clippy
cargo test --locked
```

Use isolated Regtest or Testnet environments for blockchain integration. Never use production wallets, spending keys or real funds for tests. Keep RPC credentials, wallet files and tokens outside version control.

## 5. Contribution workflow

1. Discuss and identify the relevant User Story or issue.
2. Synchronize with upstream main and create a focused branch.
3. Implement a small, reviewable change with relevant tests and documentation.
4. Run the quality checks.
5. Push signed commits and open a Pull Request.
6. Address review feedback and wait for approval and required checks.

```bash
git fetch upstream
git switch -c feat/US-001-monetary-amount upstream/main
```

Use the [Git Conventions](docs/en/GIT-CONVENTIONS.md). Example:

```bash
git commit -S -m "feat(domain): [US-001] implement monetary amount"
git push -u origin feat/US-001-monetary-amount
```

## 6. Engineering principles

Use the ubiquitous language consistently. Keep business rules independent of infrastructure through ports and adapters. Apply TDD to business behavior and BDD acceptance criteria where appropriate. Prefer explicit errors, deterministic tests and integer atomic units for monetary calculations. Never introduce spending-key access into the gateway.

## 7. Quality checks

```bash
cargo fmt --all -- --check
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo test --locked --all-features
```

These are the initial checks; additional integration and security checks will be introduced as the project grows. Document prerequisites for tests that require external services. Do not merge failing changes into main.

## 8. Documentation and diagrams

English is the canonical documentation language. Keep documentation consistent with code and accepted business rules. Mark proposals and unvalidated assumptions explicitly.

Store diagrams under `docs/assets/diagrams/` with an editable `.excalidraw` source and a matching `.svg` export. Update both in the same commit, use meaningful filenames and alt text, and link to the source from the relevant Markdown section. Prefer shared assets over duplicating diagrams across languages. Never include secrets or private wallet data in examples.

## 9. Translations

Supported documentation languages: English (`en`), French (`fr`), German (`de`), Italian (`it`), Spanish (`es`), Simplified Chinese (`zh-CN`), Russian (`ru`) and Arabic (`ar`). Preserve User Story IDs, technical identifiers and filenames. Keep translations aligned with the English source, mark unreviewed translations and support right-to-left reading for Arabic. See the [translation policy](docs/TRANSLATIONS.md) as it is developed.

## 10. Pull Requests and review

Describe the problem, solution, related User Story, test results, documentation changes and security implications. Link the GitHub issue when applicable. Keep unrelated changes separate. Reviewers should focus on correctness, maintainability, privacy and acceptance criteria. Maintainers decide whether a change is ready to merge; the proposed default is a merge commit to preserve contribution history.

## 11. Security and privacy

Report suspected vulnerabilities privately according to [SECURITY.md](SECURITY.md). Do not publish exploit details, credentials, viewing keys, seeds, personal data or production wallet logs in public issues. Redact sensitive information from examples and diagnostics.

## 12. Licensing

ZMR Pay is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE). Unless explicitly stated otherwise, contributions intentionally submitted for inclusion are offered under both licenses, without additional terms. Only submit material you have the right to contribute.

## 13. Community

Be respectful, explain your reasoning, welcome constructive feedback and help newcomers. No contribution is too small when it improves the project.
