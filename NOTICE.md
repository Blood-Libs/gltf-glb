# NOTICE

`gltf_glb` (`Blood-Libs/gltf-glb`) is an independent, clean-room pure Blood
implementation of the Khronos glTF 2.0 specification and Binary glTF (GLB)
container format, including streaming JSON parsing, structural validation,
typed binary accessor reading (stride, sparse overrides, and `data:` base64
URIs), and JSON/GLB serialization.

## Upstream Reference Studied

- **Project:** `gltf-rs/gltf` (`gltf` / `gltf-json` v1.4.1)
- **Repository:** <https://github.com/gltf-rs/gltf>
- **Commit SHA studied:** `50d65229477fe5f785c2c90df21eb59c93ea2261`
- **Original Authors / Copyright:** Copyright (c) 2017 The gltf Library Developers (David Harvey-Macaulay and contributors)
- **Original License:** Dual-licensed under `MIT OR Apache-2.0`
- **Specification Reference:** Khronos Group glTF 2.0 Specification
  (<https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html>)

This repository contains no source code copied verbatim from `gltf-rs/gltf`.
All Blood source files are original clean-room implementations written to conform
with the Khronos glTF 2.0 specification and are licensed under the MIT License
(see `LICENSE`).
