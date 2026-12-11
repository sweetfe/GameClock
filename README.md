# Game Clock

A small Android app (built with Capacitor) that converts UTC event times to your local time and back, with live clocks and a "is this a good time to play?" verdict. DST is handled automatically.

## Build

```bash
npm install
npx cap sync android
npx cap open android   # opens Android Studio
```

The web app lives in `www/index.html`. Release signing keys are intentionally not in this repo.
