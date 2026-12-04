# Third-party software, native libraries, and model notices

This file records third-party components identified in the `fdroid-preparation` branch. The MIT licence in [LICENSE](LICENSE) applies only to original Skip AI code; it does not relicense third-party software or model weights.

## Android application dependencies

The following direct dependencies are declared in `app/build.gradle.kts` or `gradle/libs.versions.toml`.

| Component | Declared version | Licence | Upstream |
|---|---:|---|---|
| AndroidX Activity KTX | 1.13.0 | Apache-2.0 | https://developer.android.com/jetpack/androidx |
| AndroidX AppCompat | 1.7.1 | Apache-2.0 | https://developer.android.com/jetpack/androidx |
| AndroidX ConstraintLayout | 2.2.1 | Apache-2.0 | https://developer.android.com/jetpack/androidx |
| Google Material Components for Android | 1.14.0 | Apache-2.0 | https://github.com/material-components/material-components-android |
| Markwon Core | 4.6.2 | Apache-2.0 | https://github.com/noties/Markwon |
| AndroidX Security Crypto | 1.1.0-alpha06 | Apache-2.0 | https://developer.android.com/jetpack/androidx |
| AndroidX Room Runtime | 2.8.1 | Apache-2.0 | https://developer.android.com/jetpack/androidx |
| Airbnb Lottie for Android | 6.4.0 | Apache-2.0 | https://github.com/airbnb/lottie-android |

The AndroidX and Material Components projects use the Apache License 2.0. Markwon and Lottie identify Apache-2.0 in their upstream project/release metadata.

### Test-only dependencies

These are declared with Gradle's test configurations and are not intended to be packaged in the production APK:

| Component | Declared version | Licence | Upstream |
|---|---:|---|---|
| JUnit 4 | 4.13.2 | EPL-1.0 | https://github.com/junit-team/junit4 |
| AndroidX Test Ext JUnit | 1.3.0 | Apache-2.0 | https://developer.android.com/jetpack/androidx |
| AndroidX Espresso Core | 3.7.0 | Apache-2.0 | https://developer.android.com/jetpack/androidx |

Gradle/Android Gradle Plugin, the Foojay toolchain resolver, Android SDK/NDK build tools, and other build-time tools are not application runtime dependencies and are not included in the APK as application libraries.

**Transitive dependency note:** Gradle resolves additional transitive artifacts for the dependencies above. Their exact versions depend on the resolved dependency graph for the release build. Before a tagged release, generate and archive the resolved runtime dependency report and check its licence metadata; do not treat this direct-dependency list as a substitute for that release-specific report.

## Native inference engine and packaged native libraries

Skip AI uses llama.cpp and ggml for local GGUF inference. The JNI bridge in `app/src/main/cpp/qwen_native.cpp` is Skip AI project code and calls the llama.cpp API. The corresponding upstream headers are present under `app/src/main/cpp/llama-include/` and `app/src/main/cpp/ggml-include/`.

- **Projects:** llama.cpp and ggml, https://github.com/ggml-org/llama.cpp
- **Licence:** MIT
- **Source/build provenance recorded by the developer:** Termux package repository commit `f805c57a2d0b7cc171e599303ce2040f6e1bfe15` (2026-09-25; commit message: “llama: fix tensor split for fused qkv with uneven K/V head sizes (#29294)”).
- **Reported upstream library versions from that build:** ggml `0.25.3`; llama `0.5.0`.
- **Android build:** the checked-in ARM64 libraries were produced for Android using NDK r29. The app currently packages only `arm64-v8a`.
- **Upstream licence:** https://github.com/ggml-org/llama.cpp/blob/master/LICENSE

The native library files present in the ARM64 JNI library directory are the llama.cpp/ggml shared-library family and its C++ runtime:

- `libggml-base.so`, `libggml-base.so.0`, `libggml-base.so.0.25.3`
- `libggml-cpu.so`, `libggml-cpu.so.0`, `libggml-cpu.so.0.25.3`
- `libggml.so`, `libggml.so.0`, `libggml.so.0.25.3`
- `libllama.so`, `libllama.so.0`, `libllama.so.0.5.0`
- `libllama-common.so.0`, `libllama-common.so.0.5.0`
- `libmtmd.so.0`, `libmtmd.so.0.5.0`
- `libc++_shared.so` — LLVM/NDK C++ shared runtime; Apache-2.0 with LLVM exceptions. See https://llvm.org/LICENSE.txt.

The versioned and unversioned llama.cpp/ggml filenames above are shared-library names from the same upstream native build, not separate application features. The llama.cpp/ggml components are MIT-licensed. The C++ runtime retains its own licence and notices.

The current `QwenBridge.kt` loads `ggml-base`, `ggml-cpu`, `ggml`, and `llama`; `CMakeLists.txt` imports `libllama.so` and links the Skip AI JNI bridge to it. The `libllama-common` and `libmtmd` files are present in the packaged native directory but are not explicitly loaded by this bridge. They are still disclosed here because they are distributed in the app.

The current branch does not contain `libcrypto.so.3` or `libssl.so.3`; they are therefore not listed as packaged app libraries. Android platform libraries such as libc, libdl, libm, and liblog are provided by Android and are not third-party files bundled in this JNI directory.

## Downloadable GGUF models

The app offers these models as optional downloads. They are **not bundled in the APK** and are not covered by Skip AI's MIT licence. Each model is supplied by its model publisher; users download it from the linked model repository.

| Model shown in Skip AI | Downloaded file | Publisher / source | Declared model licence |
|---|---|---|---|
| Qwen2.5-0.5B | `qwen2.5-0.5b-instruct-q4_k_m.gguf` | https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF | Apache-2.0 |
| Qwen3-0.6B | `Qwen3-0.6B.Q4_K_M.gguf` | https://huggingface.co/QuantFactory/Qwen3-0.6B-GGUF | Apache-2.0 |
| GRAFT-1B | `GRAFT-1B-SysPrompt-Q6_K.gguf` | https://huggingface.co/SmallAICreator/GRAFT-1B | Apache-2.0 |
| GMiDo-1B | `GMiDo-1B-Q6_K.gguf` | https://huggingface.co/SmallAICreator/GMiDo-1B | Gemma Terms of Use (not Apache-2.0 or MIT) |
| Qwen2.5-1.5B | `Qwen2.5-1.5B-Instruct-Q3_K_M.gguf` | https://huggingface.co/tensorblock/Qwen2.5-1.5B-Instruct-GGUF | Apache-2.0 |

Model licences and attribution must be read from the model cards and the original model terms, not inferred from the GGUF format or from the licence of llama.cpp. In particular, **GMiDo-1B is distributed under Google's Gemma Terms of Use and Gemma Prohibited Use Policy**; it is not an ordinary Apache-2.0 model. Its availability in the app must be specifically reviewed for F-Droid policy and user expectations. See https://ai.google.dev/gemma/terms and the GMiDo model card above.

The Qwen GGUF files are quantized distributions of Qwen models; the model repositories identify them as Apache-2.0. GRAFT-1B identifies itself as Apache-2.0 and describes its Qwen3 lineage. Keep the linked model cards available to users because publishers may update model files or terms.

## Online AI service

Skip AI can send selected text and prompts to OpenRouter when the user chooses online processing. OpenRouter is an external service, not a library bundled in the APK, and has its own terms and privacy policy: https://openrouter.ai/privacy. This service use is separate from the licences listed above.

## Licence texts

- MIT: https://opensource.org/license/mit
- Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0
- Eclipse Public License 1.0: https://www.eclipse.org/legal/epl-v10.html
- LLVM licence and exceptions: https://llvm.org/LICENSE.txt
- Gemma Terms of Use: https://ai.google.dev/gemma/terms

This inventory reflects the dependency declarations and model download URLs inspected on the `fdroid-preparation` branch, together with the native build provenance previously recorded by the developer. Recheck the resolved Gradle runtime graph, packaged APK contents, upstream model cards, and native binary directory for every release because dependency versions, download targets, and upstream terms can change.
