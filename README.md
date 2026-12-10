# libwhelk

The signed builds of the stable C ABI library for [Whelk](https://getwhelk.com).

The source is in [getwhelk/whelk](https://github.com/getwhelk/whelk), under
[`libwhelk/`](https://github.com/getwhelk/whelk/tree/main/libwhelk). The Rust
shim, `whelk-core` and the Python, JavaScript and Node bindings are Apache-2.0.
Open issues and pull requests in `getwhelk/whelk`, not here.

## What ships here

- **Signed libraries and the C header**, as release assets. The macOS library
  is a universal (arm64 + x86_64) dylib, Developer ID signed and notarized. The
  Linux library is an x86_64 shared and static library. Each release lists the
  SHA-256 of every file.
- **The Apache-2.0 bindings** (Python, JavaScript, Node) as their own package
  release.

See the [latest release](https://github.com/getwhelk/libwhelk/releases/latest).
