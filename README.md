# wasm

Host-oriented primitives for Mire programs targeting WASI or freestanding
`wasm32-unknown-unknown`.

Version **0.3.2** — [CHANGELOG](CHANGELOG.md).

## Usage

Add the package to `owl.toml` and load its entry point:

```toml
[dependencies]
wasm = { path = "../wasm" }
```

```mire
load wasm

pub fn main: () {
    use! host::print("Hello from Mire")
    set started = use! host::now::ms()
}
```

The `host` MVP API exposes `print`, `eprint`, `now::ms`, `now::ns`,
`random::fill`, and `env`. `memory::alloc`, `memory::free`,
`memory::read::u32`, and `memory::write::u32` provide FFI buffers with explicit
ownership.

`fetch`, `storage`, and `canvas` are not exported: there is no host ABI for
them yet, and the package does not ship placeholders.

## Status

The package reports what it offers:

```mire
load wasm
use dasu(wasm::status())
```

```
Library: wasm
Version: 0.3.2
Entry points:
  wasm::host::print        write a line to the standard output
  wasm::memory::alloc      allocate a buffer for the host
  ...
```

`wasm::version()` returns the version on its own.

## Targets

Use `wasm32-wasip1` with WASI SDK for a Wasmtime executable. Set
`WASI_SDK_PATH` or `WASI_SYSROOT`, or run the compiler inside the official
`ghcr.io/webassembly/wasi-sdk` container. Use `wasm32-unknown-unknown` for a
browser or custom host: it has no WASI or libc, so the embedder must provide
the `wasm_*` imports and an allocator/entry point.

The package tests live in `tests/symbols/`, one file per exported module. Run
them against this working tree:

```sh
mire test tests --lib-dir "$PWD/.."
```

Each file covers a success case, a limit case and an anomaly. The WASI targets
themselves are exercised by the compiler's WASM suite in `avenys`; these tests
run on the host and only check the Mire-side contract.
