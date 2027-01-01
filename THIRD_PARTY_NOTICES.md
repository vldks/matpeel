# Third-Party Notices — Matpeel

Matpeel itself (software, runtime, WebAssembly modules, WebGPU shaders, binary
model format, and trained weights) is **Proprietary — All Rights Reserved**. See
[LICENSE](LICENSE) and [WEIGHTS_LICENSE.md](WEIGHTS_LICENSE.md).

Matpeel uses third-party components, pretrained weights, and data sources under
permissive commercial-friendly licenses. Full text of the Apache License 2.0 is
provided in [licenses/Apache-2.0.txt](licenses/Apache-2.0.txt).

## Base Model & Data Sources

| Component | Role | Status in `v0.9.5` prod | License | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `timm/convnext_nano.in12k_ft_in1k` | Pretrained base backbone | Included (modified derivative) | [Apache-2.0](licenses/Apache-2.0.txt) | Official ImageNet-12k/1k checkpoint; Matpeel produces a modified, quantized derivative |
| `nobg/humans-rgba` | Human/portrait matting data | Included | [Apache-2.0](licenses/Apache-2.0.txt) | Upstream derivative of `schirrmacher/humans` |
| `Carve/carveset` | General object segmentation masks | Included | Pexels / Unsplash / MIT SOPG (images) + [Apache-2.0](licenses/Apache-2.0.txt) (masks) | Terms of use reviewed for commercial compliance |
| `KoalaAI/StockImages-CC0` / Openverse / Wikimedia CC0 | Real-world background and scene photos | Included (`KoalaAI` CC0) | CC0-1.0 / PDM | Commercially unrestricted |
| `Spawning/megalith-cc0` | CC0 1.0 photography corpus | Optional / upcoming | CC0-1.0 (images) + MIT (metadata) | Per-item CC0 1.0 license check enforced prior to ingestion |
| `joelseytre/toonout` | Optional illustration contours | Optional | CC-BY-4.0 | Attribution provided when included |

## Browser WebAssembly Notices

The browser SDK has **`0` runtime JavaScript dependencies**. Its compiled
WebAssembly core incorporates permissive open-source Rust crates licensed under
`Apache-2.0`, `MIT`, `BSD-3-Clause`, `CC0-1.0`, `MIT-0`, and (compile-time only)
`Unicode-3.0`. Required copyright notices for `BSD-3-Clause` and `MIT`-only
crates linked into the WebAssembly binary are reproduced below:

### BSD-3-Clause Notices (`ed25519-dalek`, `curve25519-dalek`, `subtle`)

- `ed25519-dalek`: Copyright (c) 2017-2019 isis agora lovecruft. All rights reserved.
- `curve25519-dalek`: Copyright (c) 2016-2021 isis agora lovecruft. All rights reserved. Copyright (c) 2016-2021 Henry de Valence. All rights reserved. Copyright (c) 2025-2026 The Beneficial AI Foundation. All rights reserved.
- `subtle`: Copyright (c) 2016-2017 Isis Agora Lovecruft, Henry de Valence. All rights reserved. Copyright (c) 2016-2024 Isis Agora Lovecruft. All rights reserved.

> Redistribution and use in source and binary forms, with or without modification,
> are permitted provided that the following conditions are met:
>
> 1. Redistributions of source code must retain the above copyright notice, this
>    list of conditions and the following disclaimer.
> 2. Redistributions in binary form must reproduce the above copyright notice,
>    this list of conditions and the following disclaimer in the documentation
>    and/or other materials provided with the distribution.
> 3. Neither the name of the copyright holder nor the names of its contributors
>    may be used to endorse or promote products derived from this software without
>    specific prior written permission.
>
> THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
> ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
> WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
> DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
> FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
> DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
> SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
> CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
> OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
> OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

### MIT Notice (`generic-array`)

- Copyright (c) 2015 Bartłomiej Kamiński

> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.

## Native & Server Runtime Dependencies

All direct and transitive Rust crates in Matpeel's native binaries and server
runtime are licensed exclusively under permissive terms verified against the
dependency graph:

`MIT`, `MIT-0`, `Apache-2.0`, `Apache-2.0 WITH LLVM-exception`, `BSD-2-Clause`,
`BSD-3-Clause`, `ISC`, `CC0-1.0`, `CDLA-Permissive-2.0`, `Zlib`, `0BSD`,
`Unlicense`, and `Unicode-3.0` (build-time proc-macro).

Copyleft licenses (`GPL`, `LGPL`, `AGPL`, `SSPL`, `BUSL`) are disallowed and
absent from the dependency graph. Exact native/server crate lists and pinned
versions are available upon request for qualified commercial compliance reviews.
