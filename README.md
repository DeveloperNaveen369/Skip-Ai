# Skip AI&#x20;

> **An Android AI assistant for everyday tasks — use AI on selected text without opening a separate chatbot.**

Skip AI brings AI assistance directly into the apps you already use. Select text, choose an action from the floating toolbar, and get a response without switching between applications.

For longer conversations, Skip AI also includes a dedicated **Chat Mode**.

## 📱 Screenshots


<p align="center">
  <img src="screenshots/screen1.jpg" width="220" alt="Screenshot 1">
  <img src="screenshots/screen2.jpg" width="220" alt="Screenshot 2">
  <img src="screenshots/screen3.jpg" width="220" alt="Screenshot 3">
  <img src="screenshots/screen4.jpg" width="220" alt="Screenshot 4">
  <img src="screenshots/screen5.jpg" width="220" alt="Screenshot 5">
  <img src="screenshots/screen6.jpg" width="220" alt="Screenshot 6">
  <img src="screenshots/screen7.jpg" width="220" alt="Screenshot 7">
  <img src="screenshots/screen8.jpg" width="220" alt="Screenshot 8">
</p>

*Screenshots will be updated to reflect the current application interface.*

## ✨ Features

### Floating AI Assistant

Select text in a supported application to access AI actions through a floating toolbar.

- **Ask AI** — Ask questions about selected text.
- **Summarize** — Get a shorter version of lengthy content.
- **Simplify** — Make difficult text easier to understand.
- **Translate** — Translate selected text into another language.
- **Write** — Generate or improve text with AI assistance.

The floating interface lets you perform small AI tasks without opening a separate chatbot or manually copying and pasting text.

### Chat Mode

Skip AI also provides a dedicated chat interface for regular AI conversations.

- Start and continue conversations.
- Access previous conversations.
- Keep conversation history available locally.
- Use the configured AI provider for chat responses.

### Local AI Models

Skip AI supports locally running GGUF language models through llama.cpp.

- Download a supported model to your device.
- Run AI inference directly on your device.
- Use supported AI features without sending prompts to an external AI provider.
- Keep model files and conversation data in the application's local storage.

Local model performance and response quality depend on the model, its size, quantization, and your device's available resources.

### Online AI Provider

Skip AI also supports online AI access through OpenRouter. Users can configure their own API key to use an online model.

Online requests are sent to the configured provider for processing and are subject to that provider's privacy policy and terms.

## 💡 Why Skip AI?

Using an AI chatbot for a small task usually requires several steps:

1. Select the text.
2. Copy it.
3. Open a separate AI application.
4. Paste the text.
5. Write a prompt and wait for the response.

Skip AI makes this process simpler:

**Select → Choose an action → Get the result.**

You can still use Chat Mode whenever you need a normal AI conversation.

## ⚙️ AI Processing and Privacy

Skip AI supports two ways of processing AI requests.

### Local Model

When using a locally installed model:

- AI prompts and selected text are processed on your device.
- Inference does not require sending your prompts to an external AI provider.
- Conversation data is stored locally in the application.
- Model files are stored in the application's local storage.

Downloading a model requires an internet connection. However, once the model is available on your device, inference can run locally.

**Your prompts are not sent to an external AI provider when using local inference.**

### Online Provider

When using an online provider such as OpenRouter:

- Prompts and selected text are sent to the configured provider.
- Processing takes place on the provider's servers.
- The provider's privacy policy and data-handling practices apply.

Choose the processing method according to your privacy and performance requirements.

## ⚠️ AI Model Limitations

AI output quality depends heavily on the model being used, especially when running smaller models on devices with limited memory.

Some features, particularly **Translation** and **Write**, may produce incomplete, inaccurate, or unstable results with certain local models.

- Smaller models may struggle with complex instructions.
- Translation quality can vary between languages and models.
- Writing and text-generation results may require manual correction.
- Response speed depends on the model and device hardware.

These limitations are related to model capabilities and are not a guarantee of consistent output. Always review important AI-generated content before using it.

## 🔧 How It Works

Skip AI uses Android's `AccessibilityService` to detect text-selection events in supported applications.

The floating assistant then provides actions for the selected text.

```text
User selects text
       ↓
AccessibilityService detects selection
       ↓
Skip AI receives the selected text
       ↓
Floating AI toolbar appears
       ↓
User chooses an AI action
       ↓
Selected AI provider processes the request
       ↓
Result appears in the floating interface
```

For local models, inference is performed on-device through llama.cpp. Online requests are handled by the configured AI provider.

## 🛠️ Technology Stack

- **Language:** Java and C++
- **Platform:** Android
- **UI:** XML
- **Text Selection:** Android AccessibilityService
- **Floating Interface:** Android WindowManager
- **Local AI Inference:** llama.cpp
- **Model Format:** GGUF
- **Online AI:** OpenRouter API
- **Conversation Storage:** Local database

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/DeveloperNaveen369/Skip-Ai.git
```

### 2. Open the project

Open the cloned project in Android Studio and allow Gradle to sync.

### 3. Build and install

Connect an Android device and run the application from Android Studio.

### 4. Grant required permissions

Enable the required permissions when prompted:

- **Accessibility Access:** Allows Skip AI to detect selected text in supported applications.
- **Display Over Other Apps:** Allows the floating assistant to appear over other applications.

The exact settings location may vary depending on your Android version and device manufacturer.

### 5. Configure AI

Choose an available AI processing method:

- **Local AI:** Download a supported GGUF model and use it for on-device inference.
- **Online AI:** Configure your own OpenRouter API key to use an online model.

Never commit API keys or other secrets to the repository.

## 🔐 Permissions

Skip AI requests permissions required for its main functionality.

| Permission              | Purpose                                                  |
| ----------------------- | -------------------------------------------------------- |
| Accessibility Service   | Detect text selection in supported applications          |
| Display Over Other Apps | Display the floating AI interface                        |
| Internet                | Download models and communicate with online AI providers |

Accessibility access is used for text-selection detection. Skip AI does not use clipboard monitoring as its text-selection mechanism.

## 📂 Project Structure

```text
Skip-AI/
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           ├── cpp/
│           ├── jniLibs/
│           ├── res/
│           └── AndroidManifest.xml
├── screenshots/
├── build.gradle
├── settings.gradle
└── README.md
```

## 🤝 Contributing

Contributions, bug reports, and suggestions are welcome.

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Submit a pull request.

## 📄 License

The project license should be specified in the repository before redistribution. Refer to the repository's `LICENSE` file for the applicable terms.

---

**Skip AI — AI assistance where you need it, without switching apps.**

Built with ❤️ using Java, C++, and llama.cpp.
