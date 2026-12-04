# Third-party software, native libraries, and model notices

The MIT licence in [LICENSE](LICENSE) applies only to original Skip AI code. Third-party components retain their own copyright notices and licence terms. This inventory reflects the dependencies declared in the current `fdroid-preparation` branch and the native-library provenance established during the Android/Termux build investigation.

## Android and Java/Kotlin dependencies

The following direct application dependencies are distributed under the Apache License 2.0 unless otherwise noted. Their transitive dependencies may have their own notices; the final release inventory should be checked against the resolved Gradle dependency graph.

| Component | Version declared by this project | Licence | Source |
|---|---:|---|---|
| AndroidX Activity KTX | 1.13.0 | Apache-2.0 | https://developer.android.com/jetpack/androidx |
| AndroidX AppCompat | 1.7.1 | Apache-2.0 | https://developer.android.com/jetpack/androidx |
| AndroidX ConstraintLayout | 2.2.1 | Apache-2.0 | https://developer.android.com/jetpack/androidx |
| Google Material Components for Android | 1.14.0 | Apache-2.0 | https://github.com/material-components/material-components-android |
| Markwon core | 4.6.2 | Apache-2.0 | https://github.com/noties/Markwon |
| AndroidX Security Crypto | 1.1.0-alpha06 | Apache-2.0 | https://developer.android.com/jetpack/androidx |
| AndroidX Room runtime and annotation processor | 2.8.1 | Apache-2.0 | https://developer.android.com/jetpack/androidx |
| Airbnb Lottie for Android | 6.4.0 | Apache-2.0 | https://github.com/airbnb/lottie-android |

### Test-only dependencies

These are declared for tests and are not application runtime features:

| Component | Version declared by this project | Licence | Source |
|---|---:|---|---|
| JUnit | 4.13.2 | EPL-1.0 | https://github.com/junit-team/junit4 |
| AndroidX Test Ext JUnit | 1.3.0 | Apache-2.0 | https://developer.android.com/jetpack/androidx |
| AndroidX Espresso Core | 3.7.0 | Apache-2.0 | https://developer.android.com/jetpack/androidx |

The Android Gradle Plugin (9.2.1), Foojay toolchain resolver (1.0.0), Gradle, CMake, and Android NDK are build tools, not app runtime libraries. Their own distribution terms apply to the build environment. The version-catalog entries for AndroidX Core KTX (1.17.0) and DataStore Preferences (1.2.0) are not included in the application dependency list in the current app module, so they are not listed as shipped runtime dependencies.

## Native inference engine

Skip AI uses the upstream **llama.cpp** project and its **ggml** tensor backend.

- Upstream project: https://github.com/ggml-org/llama.cpp
- Licence: MIT
- Upstream copyright notice: Copyright (c) 2023-2026 The ggml authors (retain the notice supplied with the corresponding source revision).
- Native build provenance: the checked-in ARM64 libraries were built in the Termux environment from the llama.cpp/ggml source package. The upstream llama.cpp source revision used for that Termux build was `f805c57a2d0b7cc171e599303ce2040f6e1bfe15` (2026-09-25; “llama: fix tensor split for fused qkv with uneven K/V head sizes”, PR #29294). This is a llama.cpp source commit, not a Termux package-repository commit.
- The llama.cpp/ggml shared-library versions recorded from that build are ggml 0.25.3 and llama 0.5.0.
- The app's JNI bridge, `qwen_native.cpp`, is project code; it calls the llama.cpp C API. The CMake configuration imports `libllama.so`, and `QwenBridge.kt` loads `libggml-base.so`, `libggml-cpu.so`, `libggml.so`, and `libllama.so`.

The native library directory also contains the llama.cpp common and multimodal shared-library outputs (`libllama-common.so.0.5.0` and `libmtmd.so.0.5.0`, with their SONAME links). They originate from the same llama.cpp/ggml build and are MIT-licensed. They are not explicitly loaded by `QwenBridge.kt` or linked by the app's current CMake file; they are nevertheless listed here because they are present in the native-library directory and may be packaged.

The directory also contains the versioned and unversioned SONAME files for ggml and llama (for example `libggml.so`, `libggml.so.0`, and `libggml.so.0.25.3`). These are names/SONAME variants of the same upstream libraries, not separate third-party projects.

### C++ runtime

- `libc++_shared.so` is the LLVM libc++ shared C++ runtime supplied by the Android NDK.
- Licence: Apache-2.0 with the LLVM Exceptions.
- Upstream licence: https://llvm.org/LICENSE.txt
- NDK information: https://developer.android.com/ndk

### OpenSSL libraries

The Termux environment used during the native build also contained OpenSSL 3.6.5 (`libcrypto.so.3` and `libssl.so.3`). Those two files are **not present** in the current `fdroid-preparation` branch's `app/src/main/jniLibs/arm64-v8a/` directory and are therefore not listed as bundled APK libraries. Do not copy them back without first establishing that the app needs them and adding the corresponding OpenSSL notices.

## Optional GGUF models downloaded by the user

Model weights are downloaded separately by the user at runtime; they are not bundled in the APK and are not covered by the Skip AI MIT licence. The app currently offers these model files in its model picker:

| App display name | Downloaded model | Model licence shown by the model publisher | Model repository |
|---|---|---|---|
| Qwen2.5-0.5B | `qwen2.5-0.5b-instruct-q4_k_m.gguf` | Apache-2.0 | https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF |
| Qwen3-0.6B | `Qwen3-0.6B.Q4_K_M.gguf` | Apache-2.0 | https://huggingface.co/QuantFactory/Qwen3-0.6B-GGUF |
| GRAFT-1B | `GRAFT-1B-SysPrompt-Q6_K.gguf` | Apache-2.0 | https://huggingface.co/SmallAICreator/GRAFT-1B |
| GMiDo-1B | `GMiDo-1B-Q6_K.gguf` | Gemma terms (not Apache-2.0 / MIT) | https://huggingface.co/SmallAICreator/GMiDo-1B |
| Qwen2.5-1.5B | `Qwen2.5-1.5B-Instruct-Q3_K_M.gguf` | Apache-2.0 | https://huggingface.co/tensorblock/Qwen2.5-1.5B-Instruct-GGUF |

The model publisher's model card and licence must be reviewed at the time a model is downloaded or redistributed. The links above identify the exact repositories configured in the current model picker; they are the primary references for each model's licence and attribution. In particular, GMiDo-1B is marked with the Gemma licence; users must follow Google's Gemma terms at https://ai.google.dev/gemma/terms. Do not describe Gemma-licensed weights as MIT- or Apache-licensed. The GRAFT-1B model card describes it as derived from Qwen3-1.7B and states Apache-2.0; its attribution and licence are separate from the app's code.

If Skip AI ever starts bundling model weights in a release, re-check each model's current terms, attribution requirements, redistribution rights, and F-Droid policy before including it.

## Network service

OpenRouter is an optional online inference service selected by the user. It is not bundled as a library. When online inference is used, selected text/prompts are sent to the configured provider; the provider's terms and privacy policy apply. The user supplies their own API key.

## Attribution and release checks

- Preserve the upstream licence and copyright notices when redistributing third-party code or binaries.
- This file records direct Gradle dependencies. Before a release, generate and review the complete resolved runtime dependency list so transitive libraries are not missed.
- Keep this notice with distributions that include the listed third-party components.
- Re-check model publisher terms when model URLs or model versions change.
