# Changelog

## [0.3.2] - 2026-12-04

### Changed

- **The public names are hierarchical.** Every public function and struct of
  the package is now spelled with `::` between the parts of its name, and no
  public name carries an underscore: `host::io::print::err` was
  `io_print_err`, and the memory helpers say which width they move. The rule
  is mechanical — each `_` of a name became `::` — so a name says which
  namespace it belongs to and a reader can find the rest of the family by the
  prefix. The declarations keep the `::`; the compiler normalizes a call to
  the dotted form it emits.
- **The status report is the version and the entry points.** `wasm::status()`
  answers with the version and one entry point per namespace, with a one-line
  help for each.
- **The manifest names the version it builds against.** The dependency carries
  `mire@2.1.5-beta`, and the lockfile says which version of the standard
  library the package was resolved against.

### Fixed

- **The runtime bindings are reached by their canonical path.** The memory
  helpers and the host module reached them by their short name, and the short
  name of a module follows the order the modules were loaded in. The platform
  layer has an umbrella module that asks for the same name, so a program that
  loaded `mire::pal` took the name first and the calls failed. The canonical
  path always names the module it spells, so that is what the package uses
  now.
- **The strict allowlist names the full libc surface the platform layer
  reaches.** The 0.3.1 list named eight calls, so a program that loaded the
  package was refused at the first call the list did not name. The entry now
  carries the complete set, and the `wasm_*` imports stay for the
  `wasm32-unknown-unknown` embedder.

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
