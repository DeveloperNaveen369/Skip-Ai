# Accessibility Service disclosure

Skip AI uses Android's Accessibility Service for one user-facing feature: detecting text-selection events in supported applications so it can show its floating AI toolbar.

When the service is enabled:
- Skip AI listens for text-selection accessibility events.
- It reads selected text exposed by the host application's accessibility node when available.
- It uses that text to provide the AI action selected by the user.
- The selected text may be processed locally by a downloaded model or sent to the configured online AI provider, depending on the selected processing mode.

The service is not used to monitor clipboard contents, record the screen, take screenshots, automate gestures, or control the device.

Selection detection depends on the accessibility information exposed by each application. Some apps may not expose selected text, so the feature may not work everywhere.

Users enable or disable the service through Android system Accessibility settings.
