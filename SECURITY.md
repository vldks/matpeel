# Security & Privacy Policy — Matpeel

## Browser Privacy Guarantee

In browser mode at [vladkas.com/tool/remove-background/](https://vladkas.com/tool/remove-background/):

- **No image uploads:** Image decoding, background removal, alpha matting, and
  export run entirely inside your browser via WebGPU or WebAssembly SIMD.
- **Zero third-party runtime JS dependencies:** The browser SDK ships with no
  analytics trackers, advertising scripts, or external runtime packages.
- **No extra browser permissions:** Matpeel does not request camera, microphone,
  clipboard-read, geolocation, or background network permissions. Only the
  initial signed model and runtime files are fetched from `vladkas.com` and
  cached in local `CacheStorage` for offline reuse.

## Security Model (High Level)

- **Signed model delivery:** Model bundles carry cryptographic signatures
  (including post-quantum signatures) verified by the runtime before use.
  Tampered artifacts are rejected fail-closed.
- **Modern transport:** Production delivery uses TLS 1.3 and same-origin
  resource policies to resist hotlinking and downgrade attacks.
- **Defensive input parsing:** Image inputs are validated against malformed
  headers, truncated payloads, cyclic metadata, and decompression bombs prior to
  processing.
- **Supply-chain minimization:** Zero runtime JS dependencies in the browser
  SDK; permissive-only native dependencies audited continuously.

Note: client-side execution in a general-purpose browser cannot hide model
artifacts from a user inspecting their own device memory or GPU frames. Matpeel
combines legal licensing terms, cryptographic integrity checks, access controls,
and embedded ownership watermarks rather than claiming browser DRM.

## Reporting a Vulnerability

Please **do not** open a public GitHub Issue for security vulnerabilities,
exposed credentials, or abuse vectors.

- Use **GitHub Private Vulnerability Reporting** in this repository (`Security`
  → `Report a vulnerability`), if enabled, or contact the owner through
  [https://vladkas.com](https://vladkas.com).
- Include reproduction steps, browser/OS version, and impact summary. Please
  avoid posting personal photos or third-party user data.
- Initial acknowledgment target: within 72 hours.
