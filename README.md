# Matpeel

[English](README.md) | [Русский](README.ru.md)

Matpeel is an offline-capable background removal and alpha matting engine built
for local browser execution at [vladkas.com/tool/remove-background/](https://vladkas.com/tool/remove-background/),
alongside native CLI and server runtimes sharing the same Rust core. Images
processed in the browser stay on the user's device and are not uploaded to a
server.

## Highlights

- **Local client-side execution:** Runs inside a dedicated Web Worker using
  WebGPU compute shaders, with automatic WebAssembly SIMD (`simd128`) fallback
  when WebGPU is unavailable.
- **Minimal download footprint:** Production model bundle is **`8.57 MB`**
  compressed with Brotli-11 (`10.20 MB` raw). The full browser SDK totals
  **`105.37 KiB`** Brotli-11 (`89.19 KiB` before the lazy WebGPU module) with
  **`0`** runtime JavaScript dependencies.
- **Coarse-to-fine efficiency:** Solid white backgrounds take a zero-ML
  analytical fast path; complex images refine only uncertain boundary regions
  instead of running full-resolution neural passes everywhere.
- **Signed model delivery:** Model bundles carry cryptographic signatures
  (including post-quantum signatures) verified before execution.
- **Consistent cross-platform core:** Browser WASM fallback, native CLI, and
  headless server runtimes compile from a single pure-Rust engine.

## High-Level Architecture

Rather than shipping a heavy monolithic network and a multi-megabyte generic
inference runtime, Matpeel splits matting into a four-stage cascade inside a
dedicated worker with explicit memory budgets:

```mermaid
flowchart LR
  IN["Input Image"] --> S0{"Stage 0: Solid White?"}
  S0 -- "Yes" --> OUT["RGBA PNG Cutout"]
  S0 -- "No" --> S1["Stage 1: Global Semantics & Uncertainty"]
  S1 --> S2["Stage 2: Sparse Boundary Refinement"]
  S2 --> S3["Stage 3: Analytical Color Unmixing"]
  S3 --> OUT
```

| Stage | Responsibility | Key Property |
| :--- | :--- | :--- |
| **Stage 0 — Analytical Fast Path** | Detects studio white backgrounds and graphics, preserving soft shadows and enclosed openings | Zero neural inference, minimal latency and RAM |
| **Stage 1 — Global Pass** | Estimates coarse alpha mask and per-region uncertainty across the full image | Bounded compute cost independent of input megapixels |
| **Stage 2 — Sparse Boundary Refiner** | Runs high-resolution refinement strictly on uncertain edge tiles | Leaves confident foreground/background interiors untouched |
| **Stage 3 — Color Decontamination** | Removes background color spill from semi-transparent edges (hair, glass, soft borders) | Analytical multi-scale solver with zero extra weights |

### Execution & Delivery Stack

- **Custom compact runtime:** Replaces generic graph interpreters with a flat
  binary model format and purpose-built WebGPU compute shaders plus Rust SIMD
  kernels (native and `wasm32 +simd128`).
- **Predictable GPU memory:** Tiled execution on a single WebGPU device with
  explicit buffer lifecycle management (`0 B` retained GPU allocations after
  disposal in E2E testing).
- **Offline caching & integrity:** Signed bundles are verified fail-closed on
  load and cached in browser `CacheStorage` for repeat offline runs.
- **Defensive input handling:** Image parsing rejects malformed headers,
  truncated streams, cyclic metadata, and decompression bombs before allocation.

## Current Release Snapshot

- **Production model weights:** `v0.9.5`
- **Web SDK & CLI runtime:** `v0.9.6`
- **Download size (Brotli-11):** model `8,569,277 B` (`8.57 MB`), Web SDK
  `107,898 B` (`105.37 KiB` total; `89.19 KiB` core)
- **Measured latency (headless Chrome, WebGPU):** `~0.94–1.09 s` on
  `1.4–1.6 MP` portraits, `~1.92 s` on `~4.2 MP` complex scenes, `~2.55 s` on
  `12 MP` images (`~144.85 MB` peak memory)

Detailed measurements and methodology are in [BENCHMARKS.md](BENCHMARKS.md).

## Minimum Requirements (Browser)

- **Recommended:** Chromium-based browser, Safari, or Firefox with **WebGPU**
  enabled.
- **Fallback:** Modern browser supporting **WebAssembly SIMD** (`simd128`) and
  Web Workers (Chrome 91+, Firefox 89+, Safari 16.4+).
- **Offline mode:** Uses browser `CacheStorage` after the first model download.

## Documentation

| File | Description |
| :--- | :--- |
| [README.md](README.md) | Project overview, high-level architecture, and FAQ (English) |
| [README.ru.md](README.ru.md) | Project overview, high-level architecture, and FAQ (Russian) |
| [BENCHMARKS.md](BENCHMARKS.md) | Bundle sizes, browser/CLI latency, memory, and evaluation trends |
| [CHANGELOG.md](CHANGELOG.md) | Public release history |
| [SECURITY.md](SECURITY.md) | Privacy guarantees, security model, and vulnerability reporting |
| [LICENSE](LICENSE) | Software license (All Rights Reserved) |
| [WEIGHTS_LICENSE.md](WEIGHTS_LICENSE.md) | Model weights license and usage terms |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | Third-party attributions and license texts |

## FAQ

### Does Matpeel upload my images to a server?
No. In browser mode at `vladkas.com/tool/remove-background/`, decoding, background removal, and PNG
export run locally in your browser via WebGPU or WebAssembly. Image files stay
on your device.

### How does Matpeel work offline?
Once the browser downloads and verifies the signed model and runtime assets, it
stores them locally in `CacheStorage`. Repeat runs work without a network
connection.

### How large is the initial download?
The production model is `8.57 MB` compressed with Brotli-11 (`10.20 MB` raw).
The Web SDK adds `105.37 KiB` compressed (`89.19 KiB` before the lazy-loaded
WebGPU shader module).

### Which browsers are supported?
Desktop and mobile browsers with WebGPU run fastest. Devices without WebGPU fall
back automatically to WebAssembly SIMD (`simd128`) inside a Web Worker.

### How does Matpeel avoid running a heavy model on every pixel?
Matpeel uses a coarse-to-fine cascade: solid white backgrounds take an
analytical fast path, global structure is predicted once at compact resolution,
high-resolution refinement runs only on uncertain edge regions, and color spill
is removed analytically.

### What licenses cover Matpeel and its components?
Matpeel software and model weights are proprietary (`All Rights Reserved`) and
licensed for use on authorized `vladkas.com` properties; see [LICENSE](LICENSE)
and [WEIGHTS_LICENSE.md](WEIGHTS_LICENSE.md). Third-party open-source libraries,
base models, and data sources are listed with their permissive licenses in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

### Can I self-host Matpeel or reuse the weights in another app?
Written permission from the copyright holder is required to copy, mirror,
hotlink, or run Matpeel software or model weights outside authorized
`vladkas.com` properties.

### How do I report a security issue?
See [SECURITY.md](SECURITY.md) for responsible disclosure instructions.

## Contact

- Web tool: [https://vladkas.com/tool/remove-background/](https://vladkas.com/tool/remove-background/)
- Author: Vladislav Kasatkin — [https://vladkas.com](https://vladkas.com)
- Issues & feedback: GitHub Issues in this repository
