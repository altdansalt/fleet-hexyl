# hexyl 0.17.0

## Targets

- `legacy_build` runs upstream `cargo build --locked --offline --release --bin hexyl` with the pinned Bazel Rust toolchain.
- `legacy_binary` exposes the Cargo-built release `hexyl`.
- `legacy_test` runs upstream `cargo test --locked --offline` in a Bazel test action.
- `bazel_build` and `bazel_binary` build the same binary with native `rules_rust`; the exposed binary is forced through `opt_binary`.
- `bazel_test` runs Bazel-compiled upstream unit tests. The upstream integration file is excluded on the Bazel side for the documented runfiles path reason below.
- `parity_test` compares curated CLI cases byte-for-byte between the legacy and Bazel release binaries.

## Build profile

Upstream installs with Cargo, so the shipped binary profile is Cargo's release profile. `legacy_build` uses `--release`; `bazel_binary` wraps the native `rust_binary` with `@hello_build//tools:compilation_mode.bzl%opt_binary` so debug assertions and overflow checks match release behavior.

The upstream suite runs in Cargo's dev profile on the legacy side (`cargo test`) and in Bazel fastbuild `rust_test` targets on the native side, matching upstream's test profile rather than the installed binary profile.

## Upstream suite

The 0.17.0 archive includes `src/tests.rs` unit tests and one integration file, `tests/integration_tests.rs`, plus fixtures under `tests/examples/`. `legacy_test` runs the unmodified Cargo suite offline. `bazel_test` wires the library and binary unit tests as Bazel `rust_test` targets.

Excluded upstream test files: `tests/integration_tests.rs` is excluded on the Bazel side because every test changes directory to `tests/examples` before spawning `assert_cmd::cargo_bin!("hexyl")`. Cargo provides an absolute `CARGO_BIN_EXE_hexyl`; Bazel's `$(rootpath :hexyl)` is runfiles-relative, so the binary path no longer resolves after that `chdir`. The file still runs in `legacy_test`, and `upstream_inventory_test` records the exclusion.

## Parity evidence

`parity_test` compares the release-profile Cargo and Bazel binaries on version output, stdin rendering, fixture rendering with a length limit, and shell-completion output. No output normalization is applied. The Cargo upstream suite passes in `legacy_test`; Bazel-side upstream coverage is the unit-test tier because of the integration-test runfiles gap above.

## Known gaps

The port covers the Linux CLI behavior in the release archive. It does not model packaging artifacts, manpage generation, or installation paths. Bazel-side integration coverage is weaker than Cargo-side coverage until hello_build has a generic absolute `CARGO_BIN_EXE_*` story for chdir-heavy Rust integration tests. `vendor_crates.bzl` and the crate annotations in `MODULE.bazel` are generated pinned data and should be regenerated when `Cargo.lock` changes.
