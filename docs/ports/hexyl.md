# hexyl fleet port

Upstream: hexyl 0.17.0 from `https://github.com/sharkdp/hexyl/archive/refs/tags/v0.17.0.tar.gz`.

Port run: Codex in the exe.dev VM on 2026-06-10. Initial scouting and implementation took roughly 1 hour of wall-clock time.

Capability path: paved Rust/Cargo path using `@hello_build//tools:cargo.bzl%legacy_cargo`, `legacy_cargo_test`, `rules_rust`, and `crate_universe`.

What broke:

- The pinned hello_build commit evaluates an npm module extension from its own module graph during `bazel mod show_extension`, and that extension currently reports a pnpm lifecycle-hook configuration error. The crate_universe output still listed the `hexyl_crates` repositories, so the generated strict Bzlmod imports and vendor annotations were filtered from that output without changing hello_build.
- The upstream integration test helper changes directory to `tests/examples` before spawning `CARGO_BIN_EXE_hexyl`. This was wired first and failed for the expected reason: Cargo's path is absolute, while Bazel's `$(rootpath :hexyl)` is runfiles-relative and does not resolve after `chdir`. The file is excluded from Bazel-side upstream coverage in `upstream_inventory_exclusions.txt` and remains covered by `legacy_test`.

Review findings:

- The release archive ships `Cargo.lock`, so no vendored lockfile patch is needed.
- Upstream has no first-class Bazel support in the 0.17.0 archive.
- All upstream `tests/*.rs` files are reconciled by `upstream_inventory_test`; the single integration file is a documented Bazel-side exclusion.

Residue:

- The port does not add generic hello_build wrappers; it stays on the existing paved Cargo path.
- A generic absolute `CARGO_BIN_EXE_*` helper for chdir-heavy Rust integration tests would let this port restore Bazel-side integration coverage without patching upstream sources.
- Regenerate `MODULE.bazel` crate annotations and `vendor_crates.bzl` after any upstream version or lockfile change.

## Review (Claude, 2026-06-10, adversarial pass)

- No defects found. Verified hands-on: legacy_test runs the full upstream
  suite offline (10 lib + 5 bin units + 41 integration tests); the
  Bazel-side unit targets count 15 real tests (not vacuous); the
  inventory goes red when the exclusion is removed; the README states the
  Bazel-side coverage asymmetry plainly.
- The whole-file integration exclusion is structurally true: every test
  goes through a helper that chdirs to tests/examples before spawning the
  compile-time `cargo_bin!` path. Same class as rmux's per-test skips,
  concentrated by upstream's helper design.
- Harvested to hello-build backlog: (a) a generic absolute-CARGO_BIN_EXE
  capability for chdir-heavy Rust integration suites — named by two ports
  now; (b) the inventory cannot express per-side wiring (this file is
  "excluded" yet runs in legacy_test).
