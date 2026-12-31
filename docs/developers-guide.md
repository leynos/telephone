# Developers' guide

This guide records the conventions contributors need that are not in the
README: how the repository builds, and why.

## The build standard

Development, test, lint, and typecheck builds use the parallel `rustc` frontend
(`-Zthreads=8`) and, on Linux, the `mold` linker (`-Clink-arg=-fuse-ld=mold`).
These are defaults in `.cargo/config.toml`, which Cargo discovers on its own,
so a bare `cargo build` gets them. `mold` ships for Linux only, so the linker
flag lives in a Linux-only table and macOS and Windows keep their platform
linker. Cargo selects one `rustflags` source rather than merging them, so every
source repeats the same flags apart from the linker.

An assigned `RUSTFLAGS` replaces the configuration's flags, so the Makefile
recipes that set it compose the standard's flags onto any inherited value (CI's
`setup-rust` exports one). Two builds are deliberately excluded: coverage
assigns `RUSTFLAGS` without the fast flags, because a measurement should not
depend on them, and the release recipe and workflow keep the platform linker,
because they assign `RUSTFLAGS` (even an empty value displaces the
configuration). Cargo has no per-profile `rustflags`, so a direct
`cargo build --release` takes the configuration's flags unless `RUSTFLAGS` is
assigned too.

On Linux, install `mold` before building: the configuration names it, so a
build without it fails at link time. rustc passes `-fuse-ld=mold` through its
default `cc` driver, which must be GCC 12.1 or newer, or clang, so `clang` is
needed only where `cc` is an older GCC (the users' guide shows how to select
it). CI installs `mold` through `setup-rust`'s `install-mold` input.
`tests/build_standard_contract.rs` holds the standard. It reads the
configuration sources, the commands `make -n` prints for each development
target on a Linux host and a macOS host (each keeping the caller's own
`RUSTFLAGS`) and for the release target (the coverage exclusion is checked in
the workflow steps) on a Linux host, and the `setup-rust` steps of the CI
workflows (each must pass `install-mold`), so a flag lost through a recipe or
workflow edit fails there. The contract runs `make -n`, so a direct
`cargo test` needs GNU make on the `PATH`. It fails when `make` is missing
instead of skipping, so a missing tool cannot read as a pass.

### Decision record

The development builds take the parallel frontend and, on Linux, `mold`,
because frontend time and link time dominate the edit-compile cycle and neither
changes what the code means. Release and coverage are excluded because a
shipped artefact should stay on the platform linker and a measurement should
not depend on the fast flags. The standard is enforced by a contract test
rather than prose, so a recipe or workflow edit that loses a flag fails the
build.

[ADR 002](adr-002-rust-build-standard.md) records the context, the options and
the consequences.

### Cranelift

Exception: Cranelift is not the development-profile backend, and the estate has
set it aside until the review of May 2027 (concordat ADR-0004). The crate has
no tests to measure it with (a build alone proves nothing about miscompilation
or unwinding). It was last examined on `nightly-2025-09-16` (measured
2026-10-02). The pin is now `nightly-2026-12-02`, and the backend has not been
measured on it. At the review, measure the whole suite under the backend, with
CI's environment, and adopt it if every test passes.

## CodeScene coverage and the CV-005 contract

Main owns coverage publication (estate rule CV-005). A pull request measures
coverage for its own ratchet check only, in the `build-test` job of `ci.yml`
(`with-ratchet: 'true'`, `publish-artefact: 'false'`); it never contacts
CodeScene. `.github/workflows/coverage-main.yml` runs on every push to `main`
in the `codescene` environment, generates coverage again and uploads it with
`mode: upload`, guarded on `github.ref == 'refs/heads/main'` alone. The token
reaches the uploader only through its `access-token` input, never an `env`.
When the repository has no `CS_ACCESS_TOKEN` (no CodeScene project yet) the
uploader records a `CodeScene upload skipped` notice and a step-summary line
and the run still succeeds.

`make test-workflow-contracts` checks that shape. It runs the shared
`cv005-contracts check --repository .` from the commit named by
`CV005_CONTRACTS_REF` in the `Makefile` (a bump of that pin is a reviewed
change, never a silent upgrade), then the local wiring tests in
`tests/workflow_contracts`. It needs `uv`, Python 3.13 for the checker, and
`pytest` and `pyyaml`, pinned in the `Makefile`. Both runs go through the
vendored `scripts/uv_gate.py` helper (`UV_GATE`), which needs `python3` 3.9 or
newer, finds `uv` on `PATH` (outside `~/.lody`) and runs offline first with at
most one online attempt; there is no `UV` override. `make all` and CI run the
target; `.github/cv005.toml` holds the repository name and nothing else. A
Dependabot pull request merged by the automerge workflow fires no push event,
so that merge publishes nothing until the next push to `main` or a manual
`workflow_dispatch` run (shared-actions #518 tracks the fix).

A `uv` that reports only `Git operation failed` for a Git source missing from
the cache is not retried online by the helper: warm the cache once by running
`uv tool run` on that source, or use a `uv` that names the offline reason.

## Python docstring coverage

`make lint` runs `make interrogate` before Clippy. The target runs
`interrogate --fail-under 100` over `INTERROGATE_TARGETS` (`scripts tests`)
through the vendored `scripts/uv_gate.py` helper (`UV_GATE`), so `uv` and
`python3` must be on the `PATH`; CI sets them up before the Lint step. Add any
new Python directory to `INTERROGATE_TARGETS`, and run
`make interrogate INTERROGATE_TARGETS="-vv scripts tests"` to list each
undocumented definition. Interrogate rounds its percentage to one decimal, so a
repository that grows past about 2,000 definitions needs a check on the missing
count itself.

## YAML lint

`make lint` runs `make yamllint` and `make actionlint` as prerequisites.
`make yamllint` runs `yamllint --strict` over every tracked `.yml` and `.yaml`
file, reading `.yamllint.yml`, which extends the estate base
`.yamllint-estate.yml` (a verbatim copy of the estate canon; do not edit it).
The base ignores Helm chart templates (`**/charts/**/templates/`), so a tracked
file there is passed to yamllint but not checked, and a local `ignore` in
`.yamllint.yml` replaces that entry rather than adding to it. Run it from the
repository root, because yamllint resolves `extends` against the current
directory. `make actionlint` checks the GitHub Actions workflows, accepting the
runner labels in `.github/actionlint.yaml`, and runs ShellCheck over their Bash
and `sh` `run:` scripts when it is on `PATH` (it skips PowerShell steps).

Install the tools locally at the versions CI uses:
`uv tool install yamllint==1.38.0`, and the `actionlint` 1.7.12 and
`shellcheck` 0.11.0 release binaries (a package manager's builds can differ and
change what the lint reports). CI installs the same pinned versions with the
`install-yaml-lint` action of `leynos/shared-actions` before it runs
`make lint`. The `YAMLLINT` and `ACTIONLINT` variables name the commands when
they are not on `PATH`.

## Mutation testing

`.github/workflows/mutation-testing.yml` runs cargo-mutants daily over what
changed, and over everything when started by hand, through the shared
`shared-actions` workflow. It is informational: a surviving mutant points at a
test gap and blocks nothing.
