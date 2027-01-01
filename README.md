# `gltf_glb` — Pure Blood Khronos glTF 2.0 & Binary glTF (GLB) Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/gltf-glb/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/gltf-glb/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/gltf-glb@v0.1.0 --name gltf_glb`
> **Docs & Benchmarks:** [blood-libs.github.io/gltf-glb/](https://blood-libs.github.io/gltf-glb/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.108 ms | 0.163 ms | **Blood 1.51× faster** |
| WASM32 `Oz` gz | 62.9 KiB | 102.3 KiB | -39% |
| Native ELF / RSS | 603.5 KiB / 2480 KiB | 732.8 KiB / 2464 KiB | -18% ELF |
| LLVM Tests | 29/29 passed (2.15s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Complete, clean-room implementation of the **Khronos glTF 2.0** 3D scene format and **Binary glTF (GLB 2.0)** container in pure **Blood `v0.0.26`**.

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (uses only Blood's standard library: `std.json`, `std.enc`, `std.bytes`, `std.f32`/`std.f64`), zero disk/network I/O — works identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero-copy GLB framing:** `parse_glb` and `parse_glb_spans` slice the `JSON` and optional `BIN` chunks directly from input `[u8]` with **0 heap allocations** (proven by `@budget(max_heap_allocs: 0)` tests) and safely skip unknown chunk types per spec Section 4.4.2.
- **Zero-AST streaming JSON parser:** Built directly on `std.json.Pull` with zero intermediate DOM allocation, reusing a single key scratch buffer across the entire document.
- **Comprehensive structural validator:** Checks glTF 2.0 version/extensions, all cross-section indices, iterative 3-color DFS node cycle detection (zero-alloc stack fast path for `<= 64` nodes), single-parent tree invariant, `matrix` vs TRS mutual exclusion, `bufferView` bounds & `byteStride` (`4..=252`, multiple of 4), `accessor` alignment/stride/bounds/sparse rules, primitive `POSITION` bounds, and camera/image/texture/material/skin/animation constraints.
- **High-speed binary geometry readers:** Direct little-endian loads (`std.bytes.load_u{16,32}_le`, `std.f32.from_bits`) with both zero-allocation streaming cursors (`IndexCursor`, `Vec2Cursor`, `Vec3Cursor`, `Vec4Cursor`) and collecting helpers (`read_indices_u32`, `read_vec2_f32`, `read_vec3_f32`, `read_vec4_f32`, `read_mat4_f32`, `read_scalar_f32`), supporting interleaved `byteStride`, normalized integer components, `sparse` overrides, and embedded `data:...;base64,...` buffer URIs.
- **Round-trip writer:** `write_gltf_json`, `write_gltf_json_bytes`, `encode_glb`, and `write_glb` produce compact RFC 8259 glTF 2.0 JSON and 4-byte-aligned GLB containers (`0x20` JSON padding, `0x00` BIN padding).

## Installation

Add `gltf_glb` to your `package.blood`:

```blood
Package {
    name: "my_3d_app"
    src: "."
    deps: [
        Dep { name: "gltf_glb", git: "https://github.com/Blood-Libs/gltf-glb", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Load, Validate, and Stream Geometry from a `.glb` Buffer

```blood
let loaded: gltf_glb.LoadedGlb = gltf_glb.parse_glb_document(glb_bytes)?
gltf_glb.validate_with_bin(loaded.document, loaded.bin)?

let .Some(bin) = loaded.bin else { return }
let m: view gltf_glb.Mesh = loaded.document.meshes[0u64]
let prim: view gltf_glb.Primitive = m.primitives[0u64]

if prim.position_accessor() is .Some(pos_acc) {
    let cur: gltf_glb.Vec3Cursor = gltf_glb.open_vec3_cursor(loaded.document, pos_acc, bin)?
    loop {
        let .Some(v) = cur.next() else { break }
        // v is [f32; 3] read directly from the BIN chunk with zero heap allocation
    }
}

if prim.indices is .Some(idx_acc) {
    let indices: Vec<u32> = gltf_glb.read_indices_u32(loaded.document, idx_acc, bin)?
}
```

### Decode Embedded `data:` Base64 Buffers

```blood
let doc: gltf_glb.GltfDocument = gltf_glb.parse_gltf_str(gltf_json_text)?
gltf_glb.validate(doc)?
let buf0: Vec<u8> = gltf_glb.resolve_buffer_bytes(doc, 0u32, .None)?
let positions: Vec<[f32; 3]> = gltf_glb.read_vec3_f32(doc, 0u32, buf0.view_of())?
```

### Compose & Serialize a GLB Container

```blood
let doc: gltf_glb.GltfDocument = gltf_glb.GltfDocument.empty()
doc.asset.generator = .Some("my-exporter")
let glb_bytes: Vec<u8> = gltf_glb.write_glb(doc, .Some(bin_payload))?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | `@derive(Copy, Eq, Show)` `GltfError` & `Section` (zero-alloc errors) |
| `glb.blood` | Zero-copy GLB 2.0 header/chunk parser (`parse_glb`, `parse_glb_spans`) & `encode_glb` |
| `types.blood` | Full glTF 2.0 document model, OpenGL enum constants, `Transform.matrix`/`decomposed` math |
| `parser.blood` | Streaming `std.json.Pull` glTF 2.0 parser (zero AST) & `decode_data_uri` (`std.enc`) |
| `validate.blood` | Structural validator (indices, node cycle DFS, bounds, stride, alignment, sparse, cameras/skins/animations) |
| `accessor.blood` | Zero-alloc streaming cursors (`IndexCursor`, `Vec{2,3,4}Cursor`) & typed `read_*` geometry readers |
| `writer.blood` | `std.json.Writer` glTF 2.0 JSON serializer (`write_gltf_json*`) & `write_glb` |

## Feature Parity vs `gltf-rs/gltf` (v1.4.1) & Khronos glTF 2.0 Spec

| Feature | Status | Notes |
|---|---|---|
| GLB 2.0 container parse & encode | Full | Zero-copy slices (`@budget(max_heap_allocs: 0)`), unknown chunk skip, 4B `0x20`/`0x00` padding |
| `asset`, `scene`, `scenes`, `nodes` | Full | TRS & 4×4 `matrix` + `Transform.matrix` & `Transform.decomposed` polar decomposition |
| `meshes`, `primitives`, `targets` | Full | All semantics (`POSITION`, `NORMAL`, `TANGENT`, `TEXCOORD_n`, `COLOR_n`, `JOINTS_n`, `WEIGHTS_n`, `_CUSTOM`), modes `0..=6`, morph targets |
| `accessors`, `bufferViews`, `buffers` | Full | `I8/U8/I16/U16/U32/F32`, `SCALAR/VEC2..4/MAT2..4` (incl. 3.6.2.4 matrix padding), `byteStride`, `normalized`, `sparse` |
| Embedded `data:` base64 URIs | Full | Pure `std.enc.base64_decode_vec` (no external crate or I/O required) |
| `materials` (PBR), `textures`, `samplers`, `images` | Full | `pbrMetallicRoughness`, normal/occlusion/emissive textures, `OPAQUE`/`MASK`/`BLEND`, filters & wraps |
| `cameras`, `skins`, `animations` | Full | `perspective` & `orthographic`, skins (`inverseBindMatrices`, `skeleton`, `joints`), `LINEAR`/`STEP`/`CUBICSPLINE` |
| Structural validation | Full | Cross-references, iterative 3-color cycle DFS, single-parent, matrix-vs-TRS, alignment, stride, bounds |
| JSON & GLB round-trip writer | Full | Compact RFC 8259 JSON via `std.json.Writer` + `write_glb` |
| External filesystem loading / image decoding | Out of core scope | Pure core (`caps: []`); callers resolve external URIs & decode PNG/JPEG bytes at the host boundary |
| Khronos `KHR_*` / `EXT_*` typed extension structs | Phase 2 | Unknown `extensions`/`extras` objects are strictly validated & skipped during parse; `extensionsUsed`/`extensionsRequired` preserved |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `gltf` 1.4.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`9680924567168957233`), ABBA interleaving, and `5×` liveness gates. Full harness and all 134 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 128-gltf-glb Benchmark Workload (Khronos glTF 2.0 + GLB Parse, Validate & Binary Geometry Read)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.108 ms/call | 0.163 ms/call | **Blood 1.51× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2480 KiB | 2464 KiB | +1% |
| **Native ELF binary** (stripped release) | 603.5 KiB | 732.8 KiB | -18% |
| **Release build time** (cold) | 4.7s | 18.4s | 3.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.264 ms/call | 0.432 ms/call | **Blood 1.64× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 471.8 KiB / **118.9 KiB** | 394.3 KiB / 110.2 KiB | +8% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 148.3 KiB / **62.9 KiB** | 281.9 KiB / 102.3 KiB | -39% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=29 executed=29 passed=29 failed=0 skipped=0 refused=0` (2.15s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.51× faster natively** (`0.108 ms` vs `0.163 ms`) and **Blood is 1.64× faster in WASM32** (-39% `Oz` gz), with `0 unsafe`, `caps: []`, -18% native ELF, and +1% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
Inspired by the Khronos Group glTF 2.0 specification and [`gltf-rs/gltf`](https://github.com/gltf-rs/gltf) — see [`NOTICE.md`](NOTICE.md).
