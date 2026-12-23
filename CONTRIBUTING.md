# Contributing to tuitio-contract

Thanks for considering a contribution. Issues labeled **Stellar Wave** are
part of the [Drips Wave](https://www.drips.network/wave/stellar) program and
carry point values (Trivial 100 / Medium 150 / High 200) — solving them earns
a share of the wave's reward pool.

## Setup

Stack: Rust / Soroban (soroban-sdk 27, wasm32v1-none).

```bash
cargo fmt --all -- --check && cargo clippy --all-targets -- -D warnings && cargo test
```

All three checks must pass before a PR is reviewable.

## Dependency and artifact size policy

Pin every registry or Git dependency in `Cargo.toml` to one exact version with
the `=` prefix, and commit `Cargo.lock` so transitive versions and checksums
remain reproducible. CI checks direct dependency requirements. Keep
`soroban-sdk` default features disabled in production dependencies; enable
`testutils` only in dev-dependencies. Contracts should remain `no_std` and use
Soroban SDK values for contract data rather than introducing general-purpose
heap allocations. The release profile already enables size optimization,
stripping, LTO, and a single codegen unit.
Measure deployable artifacts with `stellar contract build`, as CI does; it
reports the post-optimization WASM size rather than the larger raw Cargo
artifact.

## Workflow

1. Comment on the issue you want to take, so work isn't duplicated.
2. Branch from `main`: `feat/short-description` or `fix/short-description`.
3. Keep PRs scoped to one issue. Conventional commit style
   (`feat(scope): …`, `fix(scope): …`, `test: …`, `docs: …`).
4. PRs require a passing CI run and one approval before merging.

`CHANGELOG.md` is regenerated from `feat`, `fix`, `test`, and `docs` commits
on each push to `main`. Pushing a `v*` tag creates a GitHub release with
generated notes for that version.

## Code expectations

- Match the existing style of the file you are touching.
- New contract functions need tests covering the failure paths, not just the
  happy path. New API endpoints need handler tests. New UI needs to typecheck
  and lint clean.
- No secrets in code or config — everything network-specific goes through
  environment variables.

## Reporting security issues

Do **not** open a public issue for security problems. See [SECURITY.md](SECURITY.md).
