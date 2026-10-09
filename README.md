# libddwaf-rust

This project's goal is to produce a higher level API for the Rust bindings to libddwaf: DataDog in-app WAF. It consists of 2 separate entities: the bindings for the calls to libddwaf, and the encoder which job is to convert any go value to its libddwaf object representation.

## Warning

This library is still in **preview**

## Build Dependencies

The build script for `libddwaf-sys` downloads C library releases from [DataDog/libddwaf][c-libddwaf].

[c-libddwaf]: https://github.com/DataDog/libddwaf/releases

### C standard library
In order to allow for FIPS-compliant builds, the release download uses the [`aws-lc-rs`][aws-lc-rs] crate as the
cryptographic provider for TLS, and this requires headers for the C standard library to be available.
- On `debian`-based platforms, this is provided by `apt install -y build-essential`
- On `alpine`-based platforms, this is provided by `apk add musl-dev`

[aws-lc-rs]: https://crates.io/crates/aws-lc-rs

### Clang
The `libddwaf-sys` crate uses [`bindgen`][bindgen], which requires the libclang shared library to be available.
- On `debian`-based platforms, this is provided by `apt install -y libclang-dev`
- On `alpine`-based platforms, this is provided by `apk add clang-libclang`
- On Windows, install LLVM and set `LIBCLANG_PATH` to its `bin` directory if libclang is not discovered automatically


[bindgen]: https://crates.io/crates/bindgen

## Windows

Windows x86-64, ARM64 and 32-bit x86 targets are supported and use static linking by default. The MSVC targets
`x86_64-pc-windows-msvc`, `aarch64-pc-windows-msvc` and `i686-pc-windows-msvc` use the corresponding `windows-x64`,
`windows-arm64` and `windows-win32` release archives. When cross-compiling, libclang must match the build host's
architecture; bindgen selects the target ABI from Cargo's target triple.

MSVC targets can use the prebuilt static library, but GNU targets must enable `source-static` for static linking because
the release static library depends on the MSVC C++ runtime. GNU targets can explicitly enable `dynamic` to embed
`ddwaf.dll`, or `dynamic-link` to link it dynamically. For `dynamic-link`, copy `ddwaf.dll` alongside an executable when
redistributing it; the build script does this automatically for Cargo's binaries and test executables.


## Crate Features
### `serde`
The `serde` feature (enabled by default) provides `serde` implementations for `libddwaf::objects::*` types.

### `aws-lc-rs`, `ring` and `fips`
These select the TLS crypto provider the `libddwaf-sys` build script uses to download the prebuilt `libddwaf` release;
they have no effect on the code of the final binary. `aws-lc-rs` is enabled by default. To use `ring` instead (for
example, because `aws-lc-sys` fails to build with your toolchain, or simply because it compiles faster), disable the
default features and enable `ring`:

```toml
libddwaf = { version = "2", default-features = false, features = ["ring", "serde"] }
```

`fips` uses `aws-lc-rs` in FIPS mode, and fails the build if a non-FIPS crypto library such as `ring` ends up in the
dependency graph. No provider is needed when building from source (`source-static`/`source-shared`) or using
`LIBDDWAF_PREFIX`.

### `dynamic`
The `dynamic` feature (disabled by default) causes the native `libddwaf` library to be loaded at run-time using
`libloading` instead of being statically linked into the `libddwaf-sys` crate. Enabling the `dynamic` feature can be
useful to reduce the stat-up overhead in case the `libddwaf` features are not always used (such as if the security
features are opt-in); but it increases the size of the final binary & decreases overall performance of using those
functions (due to their being dynamically dispatched).

### `dynamic-link`
Mutually exclusive with `dynamic`. Plain dynamic linking against the shared `libddwaf` library. The library (called
`libddwaf.so` on Linux and `ddwaf.dll` on Windows) must be available at runtime through the usual mechanisms of the
dynamic linker.

### `source-static`

Builds and statically links `libddwaf` from the sources distributed by the `libddwaf-src` crate instead of downloading
prebuilt release artifacts. This feature is required for static linking on Windows GNU targets. It cannot be combined
with `dynamic` or `dynamic-link`.

### `source-shared`

Builds shared `libddwaf` from the sources distributed by the `libddwaf-src` crate. It must be combined with either
`dynamic` to embed and load the library at runtime, or `dynamic-link` to link it through the system dynamic linker.

The two source features are mutually exclusive, and neither can be used when `LIBDDWAF_PREFIX` is set.
