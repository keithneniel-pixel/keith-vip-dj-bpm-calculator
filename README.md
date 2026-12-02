# DJ BPM Double-Time Calculator

A lightweight, offline-capable DJ tempo calculator.

## Features
- Enter an original BPM (1–500)
- Calculates double-time (BPM × 2)
- Calculates half-time (BPM ÷ 2)
- Reset and copy results
- Responsive dark DJ-style interface
- PWA install support and service-worker offline cache

## Run locally
Open `index.html` in a browser. For install/offline PWA features, serve this folder over HTTPS or localhost.

## Install on Android
1. Upload the contents of this folder to an HTTPS host (for example, GitHub Pages).
2. Open the hosted URL in Chrome on Android.
3. Use Chrome menu → **Install app** or **Add to Home screen**.
4. Launch it from the home screen; it can work offline after the first successful load.

## APK
This project is currently a PWA, not a signed APK. To produce an installable APK, use a trusted PWA-to-Android packaging workflow such as PWABuilder after hosting the app over HTTPS. Review package ID, app name, icon, and signing options before publishing.

## Example
- 75 BPM → 150 BPM double-time, 37.5 BPM half-time
- 150 BPM → 300 BPM double-time, 75 BPM half-time
