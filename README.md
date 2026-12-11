# Game Clock

**A native Android app (APK) that converts UTC event times to your local time, and back.**

Built for gamers coordinating events across time zones. Type in a UTC time and it instantly shows your local time, plus a verdict on whether it's a good time to play (🎮 Prime Time vs 😴 Hard Pass). Daylight saving time is handled automatically.

Built March 2026 and installed and running on a real Android phone (Samsung Galaxy A35).

## Features

- Live UTC and local clocks side by side
- UTC to local converter with "today / tomorrow / yesterday" labels
- Reverse lookup: your local time to UTC, so you can tell others
- Prime Time / Hard Pass verdict based on the local hour
- Automatic DST and time zone detection
- Custom gamepad app icon

## How it's built

The app is a single-page web app (`www/index.html`: plain HTML, CSS, and JavaScript, no framework) wrapped as a native Android app with [Capacitor](https://capacitorjs.com/). Capacitor packages the web app inside an Android project (`android/`) that Gradle builds into an installable APK.

## Build the APK

Requires Node.js and Android Studio (for the Android SDK).

```bash
npm install
npx cap sync android
cd android
./gradlew assembleDebug
```

The debug APK is created at `android/app/build/outputs/apk/debug/app-debug.apk`. Copy it to an Android phone and install it (you'll need to allow installs from unknown sources). To open the project in Android Studio instead, run `npx cap open android`.

To try just the web version, open `www/index.html` in a browser.

## Security notes

- No API keys, accounts, backend, or network calls. Everything runs on the device.
- Release signing keys are intentionally not in this repo.

## Built with AI

I designed and specified this app, tested it on my phone, and managed the build and signing process. The code was written in collaboration with Claude (Anthropic), working from my requirements.
