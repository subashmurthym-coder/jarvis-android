# JARVIS Android — starter project

A futuristic Android AI assistant based on the supplied Telegram/Anthropic Python bot.

## What is included
- Expo React Native Android app with a JARVIS-inspired dark/cyan interface.
- Chat with an Anthropic model through a Python FastAPI backend.
- Speech-to-text using the Android speech recognizer.
- Spoken replies using Android text-to-speech.
- Save/list notes, reset conversation, and local chat history.
- Backend access token so the Anthropic key is never shipped in the APK.

> This is a source project, not a prebuilt APK. Build the APK with EAS Build after configuring your own API credentials and server URL.

## 1. Backend setup

Use Python 3.10+.

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and set:
- `ANTHROPIC_API_KEY`: your private Anthropic key
- `APP_ACCESS_TOKEN`: a long random secret used by the app
- `ANTHROPIC_MODEL`: a model ID enabled for your Anthropic account

Run locally:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

For a phone to reach your development computer, use the computer's LAN IP (same Wi-Fi), e.g. `http://192.168.1.10:8000`. For use outside your Wi-Fi, deploy the backend to a hosting provider and use its HTTPS URL. Do not expose the backend publicly without HTTPS and a strong access token.

## 2. Android app setup

Install Node.js LTS, then:

```bash
cd mobile
npm install
```

Copy `.env.example` to `.env` and set:
- `EXPO_PUBLIC_API_URL`: backend base URL (no trailing slash)
- `EXPO_PUBLIC_APP_TOKEN`: same value as backend `APP_ACCESS_TOKEN`

Start the app:

```bash
npx expo start
```

For speech recognition and a real installable Android build, create an EAS development/production build (Expo Go may not include the native speech module):

```bash
npm install -g eas-cli
eas login
eas build:configure
eas build --platform android --profile preview
```

The resulting EAS build page provides the APK download when the selected profile outputs an APK.

## 3. Important security notes
- Never put `ANTHROPIC_API_KEY` in the mobile app.
- Use a unique, high-entropy `APP_ACCESS_TOKEN`; do not share it.
- Use HTTPS for a deployed backend.
- The sample backend keeps chat history and notes in memory / a local JSON file. A restart clears chat history; notes persist in `backend/notes.json`.
- Add user accounts, rate limiting, and a persistent database before making this a public multi-user service.

## 4. Voice
Tap the microphone to dictate. Tap the speaker icon to read the latest assistant response aloud. Android may ask for microphone permission and may require Google speech services to be installed.
