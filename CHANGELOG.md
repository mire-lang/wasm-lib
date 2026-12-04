# Changelog

## [0.3.1] - 2026-12-03

### Changed

- **The host primitives use the platform layer of the Mire standard library.**
  The `pal_*` declarations are gone: `host::print`, `host::eprint`,
  `host::now_ms`, `host::now_ns`, `host::random_fill` and `host::env` call
  `mire::pal::io`, `mire::pal::time`, `mire::pal::random` and `mire::pal::env`
  respectively. `host::env` now returns an owned `str`.
- **The security allowlist names the libc calls the platform layer makes**
  instead of the removed `pal_*` family, and `extern_libs` is `["c"]`. The
  list is the one the platform layer reaches, one name per call: the
  allowlist is checked for the loaded modules too, so a program that loads
  this package has to be allowed the calls the platform layer makes on its
  behalf.

## [0.3.0] - 2026-11-25

### Changed

- **Only `host` and `memory` are exported.** `wasm::fetch`, `wasm::storage` and
  `wasm::canvas` are gone. They had no host ABI and shipped placeholders, which
  made a program that loaded them look portable when it was not. A host that
  implements those capabilities belongs behind a new ABI, not behind a stub.
- **Build output is no longer tracked.** `bin/`, `target/` and the compiler
  cache are ignored, and the previously committed `bin/` tree is untracked.
- **Stale config and lock files removed** so the package is described only by
  `owl.toml`.

### Added

- `tests/symbols/` per-symbol suites for `host` and `memory`, each covering a
  success case, a limit case and an anomaly.

## [0.2.0] - 2026-11-05

- WASI host primitives: `host::print`, `host::eprint`, `host::now_ms`,
  `host::now_ns`, `host::random_fill`, `host::env`, and `memory::alloc`,
  `memory::free`, `memory::read_u32`, `memory::write_u32`.
- `wasm::status()` and `wasm::version()` report the exported surface.
