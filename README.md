# FOREX GPT 3.2.1

Flutter Android AI chat application with the supplied logo, dark/gold UI, API chat, local chat history, copy/share, theme and message-size settings.

## API
Calls `http://ittizarservice.onrender.com/gpt.php` with the user's message as query parameter `q`. Supports JSON keys `answer`, `response`, `message`, `text`, `content`, `result`, `reply`, and plain text. The endpoint is HTTP; Android cleartext is enabled for this endpoint. Use HTTPS if available.

## Local build
```bash
flutter pub get
flutter analyze
flutter test
flutter build apk --release
```

## GitHub Actions
Upload the contents of this project folder to the repository root. Run **Actions → FOREX GPT Android APK**. Download the `FOREX-GPT-3.2-APK` artifact after the workflow succeeds.

## Build status
This source package has not been compiled in this environment because Flutter/Android SDK are not installed. A successful APK is only confirmed after GitHub Actions completes analysis, tests, and release build.
