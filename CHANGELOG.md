# Changelog

Public release notes for Matpeel.

## v0.9.6 — Web SDK & Runtime Update (2026-12-31)

- Updated the browser SDK and native runtime to `0.9.6`.
- Verified total Web SDK size at `105.37 KiB` Brotli-11 (`89.19 KiB` core
  before the lazy WebGPU module) with `0` runtime JS dependencies.
- Verified headless Chrome E2E execution across WebGPU, WebAssembly SIMD
  fallback, and `CacheStorage` update behavior.

## v0.9.5 — Production Model Release (2026-12-29)

- Promoted `v0.9.5` production model weights (`8.57 MB` Brotli-11, `10.20 MB`
  uncompressed).
- Reduced error (`SAD/k`) on fixed synthetic evaluation suites vs `v0.9.4` by
  up to `−4.42%` (`−0.132` to `−0.511 SAD/k`).
- Improved runtime throughput on high-resolution complex scenes and reduced model
  bundle size by `4,020 B` Brotli-11 vs `v0.9.4`.
- Improved native runtime lifecycle handling.

## v0.9.4 — Licensing & Delivery Hardening (2026-12-28)

- Formalized licensing documentation (`LICENSE`, `WEIGHTS_LICENSE.md`, and
  `THIRD_PARTY_NOTICES.md`).
- Hardened model delivery and caching behavior; verified live WebGPU and
  WebAssembly SIMD execution in Chrome.

## v0.9.3 — Post-Quantum Signatures & Performance (2026-12-27)

- Enabled post-quantum digital signatures on model bundles verified before
  execution.
- Reduced native CPU memory usage and latency under release resource targets.
