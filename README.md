# wasm

Host-oriented primitives for Mire programs targeting WASI or freestanding
`wasm32-unknown-unknown`.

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
    set started = use! host::now_ms()
}
```

The `host` MVP API exposes `print`, `eprint`, `now_ms`, `now_ns`,
`random_fill`, and `env`. `memory::alloc`, `memory::free`,
`memory::read_u32`, and `memory::write_u32` provide FFI buffers with explicit
ownership.

The F6 host contracts are also available through `fetch`, `storage`, and
`canvas`. They intentionally use opaque integer request handles and borrowed
strings so the host owns asynchronous state and persistent storage. An
embedding host must provide the `wasm_*` externs when those operations are
used; merely loading the package does not require them at link time.

## Targets

Use `wasm32-wasip1` with WASI SDK for a Wasmtime executable. Set
`WASI_SDK_PATH` or `WASI_SYSROOT`, or run the compiler inside the official
`ghcr.io/webassembly/wasi-sdk` container. Use `wasm32-unknown-unknown` for a
browser or custom host: it has no WASI or libc, so the embedder must provide
the `wasm_*` imports and an allocator/entry point.

The repository test fixture covers both targets with:

```sh
MIRE_WASM_DOCKER_TESTS=1 ../avenys/tests/wasm_docker.sh
```
