# Third-party notices

Fridom Deploy incorporates third-party software. Each component retains its own license. This file does not license the Fridom Deploy project or assert a complete transitive binary license audit. The release provides the following upstream notices and source/rebuild references alongside the app.

| Component | Version/source binding | Included notice |
| --- | --- | --- |
| Exact 2 | `8cb38d3565e1385ec27d0770a689baaf05d3e2e6`, MIT | [License](licenses/upstream/exact-MIT.txt), [upstream third-party notice](licenses/upstream/exact-NOTICE.txt) |
| Bun, compiled into the helper | 1.4.5 | [Upstream licensing information](licenses/upstream/bun-1.4.5-LICENSE.md), including JavaScriptCore/WebKit and rebuild/relink instructions |
| age and age-keygen | 1.3.2; binary/archive pins in `tools/recovery-tools-pins.json` | [BSD license](licenses/upstream/age-1.3.2-LICENSE.txt) |
| llama.cpp and ggml | v1.2.0 / b13368, `7b923e60af99239b876f33c192b736623ab573cf`; archive and dependency hashes in `tools/local-ai-pins.json` | [MIT license](licenses/upstream/llama.cpp-v1.2.0-LICENSE.txt); completion executable and required libraries only |
| Qwen3 0.6B / 1.7B Q8_0 weights | Optional downloads from pinned official Qwen repositories; revisions/digests in `tools/local-ai-pins.json` | [Apache 2.0 license](licenses/upstream/Qwen3-Apache-2.0-LICENSE.txt); weights are not included in the app bundle |
| Hermes | Exact pin `hermes-vanilla-d412d3bd8512-v7` | [MIT license](licenses/upstream/hermes-d412d3bd8512-LICENSE.txt) |
| Fridom image supervisor's Go runtime | Source/binary pins in `tools/easy-supervisor-pins.json` | [Go notice](licenses/upstream/fridom-supervisor-Go-NOTICE.txt) |

The upstream notice inventory and exact copied-text hashes are in [licenses/upstream/manifest.json](licenses/upstream/manifest.json). Exact's upstream NOTICE lists additional vendored components and their license locations; it describes the upstream repository, not a claim that every example, font or media file is shipped in this app. Bun's license file similarly describes its linked libraries and obligations. This initial notice inventory is not a complete SPDX SBOM or independent audit of every transitive static library. Maintainers must keep it aligned if the bundled toolchain changes.

Corresponding sources and build instructions:

- [Exact pinned source](https://github.com/expo/exact/tree/8cb38d3565e1385ec27d0770a689baaf05d3e2e6) and its vendored license files. This is the official `exact2-release` line; Exact 3 migration is separate.
- [Bun 1.4.5 source](https://github.com/oven-sh/bun/tree/bun-v1.4.5) and the JavaScriptCore rebuild/relink instructions in the included Bun license. Fridom's helper source remains in the maintainer's private development repository; `tools/build-helper.ts` compiles it with Bun.
- [llama.cpp pinned source](https://github.com/ggml-org/llama.cpp/tree/7b923e60af99239b876f33c192b736623ab573cf). `tools/local-ai-runtime.ts` verifies the official macOS archive and copies the exact completion dependencies; no model server executable is included.
- [age 1.3.2 source](https://github.com/FiloSottile/age/tree/v1.3.2).
- [Hermes source revision](https://github.com/facebook/hermes/tree/d412d3bd8512).
- Fridom supervisor source remains in the maintainer's private `easy_supervisor/` tree; its Go runtime notice is also embedded in the versioned supervisor image layer.

Local preparation downloads additional pinned tools and operating-system images rather than shipping them in the app ZIP: Lima, Debian, BuildKit, Railpack, containerd, nerdctl, runc and supporting guest packages. Their manifests under `tools/` and generated runtime source bundles record exact artifact identities. Those upstream packages and the application's chosen base images have their own licenses; they are not covered by a Fridom project license. No downloaded VM image, project image, or user's build cache is included in the tester archive.
