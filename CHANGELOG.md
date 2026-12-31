# Changelog

All notable changes to `gltf_glb` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **GLB 2.0 Container (`glb.blood`):**
  - Zero-copy `parse_glb` / `parse_glb_spans` (`@budget(max_heap_allocs: 0)` proven),
    12-byte little-endian header validation, mandatory chunk 0 `JSON`, optional chunk 1
    `BIN\0`, safe skipping of unknown chunk types, and `encode_glb` / `encode_glb_into`
    with spec-compliant 4-byte padding (`0x20` for JSON, `0x00` for BIN).
- **glTF 2.0 Document Model & Math (`types.blood`, `error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `GltfError` and `Section` taxonomy.
  - Full document model covering `Asset`, `Scene`, `Node` (with `Transform.matrix` and
    `Transform.decomposed`), `Mesh`, `Primitive` (all semantics, modes `0..=6`, morph
    targets), `Accessor` (including `AccessorSparse` and Section 3.6.2.4 matrix column
    padding sizes), `BufferView`, `Buffer`, `Material` (`PbrMetallicRoughness`, normal,
    occlusion, emissive, `AlphaMode`), `Texture`, `Sampler`, `Image`, `Camera`
    (`Perspective` & `Orthographic`), `Skin`, `Animation` (`LINEAR`/`STEP`/`CUBICSPLINE`),
    and `extensionsUsed`/`extensionsRequired`.
- **Streaming JSON Pull Parser & Data URI Decoder (`parser.blood`):**
  - Zero-AST streaming parser built on `std.json.Pull` (`parse_gltf_json`, `parse_gltf_str`,
    `parse_glb_document`, `parse_gltf`, `parse_gltf_validated`).
  - Built-in RFC 2397 `decode_data_uri` (`data:...;base64,...`) powered by `std.enc`.
- **Structural Validator (`validate.blood`):**
  - Full validation of asset version, `extensionsRequired`, cross-section indices,
    iterative 3-color DFS node cycle detection (zero-alloc stack fast path for `<= 64`
    nodes), single-parent tree invariant, `matrix` vs TRS mutual exclusion, `bufferView`
    bounds & `byteStride` (`4..=252`, multiple of 4), `accessor` alignment/stride/bounds/sparse
    rules, primitive `POSITION` bounds, and camera/image/texture/material/skin/animation rules.
- **Typed Binary Geometry Readers (`accessor.blood`):**
  - Zero-allocation streaming cursors (`IndexCursor`, `Vec2Cursor`, `Vec3Cursor`, `Vec4Cursor`)
    and collecting readers (`read_indices_u32`, `read_scalar_f32`, `read_vec2_f32`,
    `read_vec3_f32`, `read_vec4_f32`, `read_mat4_f32`, `read_scalar_f32`) with interleaved
    `byteStride`, normalized integer conversion, and `sparse` override support, plus
    `resolve_buffer_bytes`.
- **JSON & GLB Writer (`writer.blood`):**
  - `write_gltf_json`, `write_gltf_json_bytes`, `write_gltf_json_into`, and `write_glb`
    using `std.json.Writer` with complete round-trip fidelity.
- **Verification Suite:**
  - 29 tests across `glb_tests.blood`, `parser_tests.blood`, `accessor_validate_tests.blood`,
    and `writer_property_tests.blood`, including `@budget(max_heap_allocs: 0)` proofs,
    `std.Tape` property tests, and zero-trap fuzzing of untrusted bytes.
