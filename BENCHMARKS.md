# Benchmarks — Matpeel

All measurements below were recorded on the production model **`v0.9.5`** and
browser/CLI runtime **`v0.9.6`**.

## 1. Artifact Sizes (Measured via `brotli -q 11`)

| Artifact | Uncompressed | Brotli-11 |
| :--- | ---: | ---: |
| Production model bundle (`.mpw`, `v0.9.5`) | `10,201,600 B` (`10.20 MB`) | **`8,569,277 B` (`8.57 MB` / `8.17 MiB`)** |
| Web SDK entry (`index.js`) | `15,576 B` | `4,747 B` (`4.64 KiB`) |
| Web Worker (`worker.js`) | `3,995 B` | `1,609 B` (`1.57 KiB`) |
| WebAssembly SIMD core (`.wasm`) | `239,513 B` | `84,979 B` (`82.99 KiB`) |
| **Core bundle subtotal** | **`259,084 B`** | **`91,335 B` (`89.19 KiB`)** |
| Lazy WebGPU engine chunk | `56,294 B` | `16,563 B` (`16.17 KiB`) |
| **Total Web SDK (`0` runtime JS deps)** | **`315,378 B`** | **`107,898 B` (`105.37 KiB`)** |

## 2. Browser Execution (Headless Chrome E2E)

Measured end-to-end in headless Chrome against the production `v0.9.5` model
with runtime `v0.9.6`:

| Workload | Backend | Measured Time | Notes |
| :--- | :--- | ---: | :--- |
| Portrait sample A (`~1.6 MP`) | WebGPU | `1,090 ms` | Worker path `1,166 ms` |
| Portrait sample B (`~1.6 MP`) | WebGPU | `943 ms` | — |
| Complex interior (`~4.2 MP`) | WebGPU | `1,923 ms` | — |
| High-res AI photo (`12 MP`) | WebGPU | `2,552 ms` | Peak `144.85 MB`; `0 B` retained GPU allocations after disposal |
| High-res white-background (`12 MP`) | WASM (analytical) | `3,151 ms` | Zero neural inference |
| Portrait sample A (`~1.6 MP`) | WASM SIMD fallback | `7,155 ms` | Automatic fallback when WebGPU is unavailable |
| Portrait sample B (`~1.6 MP`) | WASM SIMD fallback | `5,352 ms` | Automatic fallback when WebGPU is unavailable |

Additional automated browser checks verified:
- `CacheStorage` versioning and eviction on SDK updates
- Model integrity checks on load
- Zero console errors and zero page errors

## 3. Native CLI Execution (CPU, 8 Threads, 3-Run Median)

| Workload | Mode | Median Time | Peak RSS (decimal) |
| :--- | :--- | ---: | ---: |
| Portrait sample A (`~1.6 MP`) | Fast | `585.87 ms` | `98.34 MB` |
| Portrait sample A (`~1.6 MP`) | Default | `592.29 ms` | `101.81 MB` |
| Complex interior (`~4.2 MP`) | Fast | `668.68 ms` | — |
| Complex interior (`~4.2 MP`) | Default | `958.03 ms` | — |
| White-background `12 MP` (single-process test) | Analytical | `668.77 ms` | `64.69 MB` |

## 4. Evaluation Progression (`v0.9.4` → `v0.9.5`)

Measured on Matpeel's fixed synthetic evaluation suites (lower `SAD/k` is
better):

| Evaluation Set | Mode | `v0.9.4` `SAD/k` | `v0.9.5` `SAD/k` | Delta |
| :--- | :--- | ---: | ---: | ---: |
| `512px` synthetic suite | Fast | `11.805` | **`11.574`** | `−0.231` |
| `512px` synthetic suite | Default | `11.493` | **`11.361`** | `−0.132` |
| `1024px` synthetic suite | Fast | `11.560` | **`11.049`** | `−0.511` (`−4.42%`) |
| `1024px` synthetic suite | Default | `11.213` | **`10.807`** | `−0.406` (`−3.62%`) |

## 5. Robustness & Security Checks

Automated deterministic tests verify:
- Malformed, truncated, cyclic-EXIF, and oversized decompression-bomb inputs are
  rejected safely without runaway memory usage
- Tampered model bundles fail cryptographic verification immediately
- Request flooding and oversized HTTP payloads are rejected without leaking
  credentials or crashing the health endpoint

## Measurement Notes

- Browser E2E and native CLI runs were executed on macOS ARM64 hardware;
  absolute latency varies with CPU, GPU, browser version, and driver.
