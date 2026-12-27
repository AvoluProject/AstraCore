# AstraCore

AstraCore is the extracted, reusable native runtime and storage core from the existing
[AvoluProject/iDroid-X](https://github.com/AvoluProject/iDroid-X) codebase.

This repository preserves the existing implementation rather than inventing a replacement.
The original `lighttouch_*` package, C ABI, and source names are retained where practical so
the Android and Rust integrations can be migrated without a needless API break.

## What lives here

- `Portable/`: native C ABI, guest library and record storage, boot/runtime lifecycle,
  transfers, save-state plumbing, frame transport, input, and synthetic contract tests.
- `crates/lighttouch-core/`: safe Rust wrappers over the shared runtime.
- `crates/lighttouch-sys/`: raw FFI bindings and native build integration.

## What does not live here

AstraCore is **not** a complete iOS emulator or a QEMU CPU/board implementation. It does not
claim to boot iPhone X / D22AP or any iOS release by itself. QEMU machine/TCG work belongs in
AstraVM/AstraCPU, firmware preparation belongs in the boot track, and Android UI/service code
remains in iDroid-X. The existing firmware catalog and firmware workflow are intentionally
left in iDroid-X for a later, separately audited migration.

## Build and test

Requirements: Rust stable (edition 2024), a C/C++17 toolchain, CMake 3.22+, zlib, OpenSSL 3
development headers, and pkg-config.

```sh
cargo test --workspace

cmake -S Portable -B build/portable \
  -DLIGHTTOUCH_BUILD_TESTS=ON \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build/portable --parallel 2
ctest --test-dir build/portable --output-on-failure
```

The CMake build uses the checked-in QEMU ABI headers in
`crates/lighttouch-sys/engine-include` by default. Set `LIGHTTOUCH_QEMU_SOURCE` to a compatible
qemu-ios checkout when you need to compile against that checkout's exported headers.

These are host-side compile and synthetic regression checks. They do **not** prove that a
guest firmware image boots, that a board model is complete, or that SpringBoard is reached.

## Provenance and licensing

The initial extraction is based on the existing iDroid-X repository. Preserve its source
notices and the licenses of all linked or bundled dependencies. This repository is distributed
under GPL-2.0-or-later; see [LICENSE](LICENSE).
