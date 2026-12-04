# Skip AI

> AI assistance on selected text, without opening a separate chatbot.

Skip AI brings quick AI actions into the apps you already use. Select text in a supported app, choose an action from the floating toolbar, and view the result without switching applications. It also includes a dedicated Chat Mode for regular conversations.

## Features

### Floating AI assistant
- **Ask AI** — ask a question about selected text.
- **Summarize** — shorten lengthy content.
- **Simplify** — make difficult text easier to understand.
- **Translate** — translate selected text.
- **Write** — generate or improve text.

### Chat Mode
Use a dedicated chat interface for longer conversations and access locally stored conversation history.

### Local AI
Skip AI supports GGUF language models through llama.cpp. After a model has been downloaded, supported inference can run on-device without sending prompts to an external AI provider.

### Online AI
Skip AI supports OpenRouter. When online processing is selected, prompts and selected text are sent to the configured provider. Its privacy policy and data-handling terms apply. Configure your own API key in the app; do not commit API keys to the repository.

## Screenshots

<p align="center">
  <img src="screenshots/screen1.jpg" width="220" alt="Skip AI screenshot 1">
  <img src="screenshots/screen2.jpg" width="220" alt="Skip AI screenshot 2">
  <img src="screenshots/screen3.jpg" width="220" alt="Skip AI screenshot 3">
  <img src="screenshots/screen4.jpg" width="220" alt="Skip AI screenshot 4">
  <img src="screenshots/screen5.jpg" width="220" alt="Skip AI screenshot 5">
  <img src="screenshots/screen6.jpg" width="220" alt="Skip AI screenshot 6">
  <img src="screenshots/screen7.jpg" width="220" alt="Skip AI screenshot 7">
  <img src="screenshots/screen8.jpg" width="220" alt="Skip AI screenshot 8">
</p>

## Accessibility and permissions

Skip AI uses Android's Accessibility Service to detect text-selection events in supported applications and retrieve selected text when the host app exposes it. It does not use clipboard monitoring as its text-selection mechanism.

The app also requires display-over-other-apps permission to show the floating assistant and internet access for model downloads and online requests. See [ACCESSIBILITY.md](ACCESSIBILITY.md) for the disclosure.

## Privacy and processing

- **Local mode:** inference is performed on-device using a downloaded model.
- **Online mode:** prompts and selected text are sent to the configured online provider.
- Conversation history is stored in the app's local Room database.
- Model files are stored in app-specific storage.

Downloading a model requires internet access. Model output quality and speed depend on the selected model and device hardware. Smaller local models may produce incomplete or inaccurate translations and writing suggestions. Review AI-generated content before relying on it.

## Build from source

1. Clone this repository.
2. Open it in Android Studio.
3. Allow Gradle to sync.
4. Build and run the app on a compatible Android device.

The current app configuration targets Android API 36, supports Android API 28 and newer, and packages native libraries for `arm64-v8a`.

## Technology

- Java, Kotlin and C++
- Android XML layouts
- Android AccessibilityService and WindowManager
- Room database
- llama.cpp and GGUF models
- OpenRouter API

## Third-party components and models

The MIT licence in [LICENSE](LICENSE) applies to original Skip AI project code. It does not replace licences for third-party libraries, bundled native binaries, artwork, or downloaded GGUF models. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md); the component inventory and native binary provenance must be completed before redistribution.

## Contributing

Bug reports and contributions are welcome. Please include steps to reproduce issues and avoid sharing API keys, private prompts, or other personal data.

## Licence

Skip AI original project code is licensed under the MIT License. See [LICENSE](LICENSE).
