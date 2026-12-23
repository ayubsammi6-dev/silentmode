# Silent Mode

**One tap. Total silence.**

Silent Mode is an Android app (package `com.yakub.silentmode`) that silences ALL notifications, calls and alerts with a single tap — until you turn it back on. A per-app allowlist lets chosen apps through.

## Features

- **One-tap silence** — notifications, calls and alerts, all silenced at once.
- **Per-app allowlist** — chosen apps still come through (their notifications appear silently while ON).
- **Full app scan** — every installed app with its notification status.
- **Blocked notification log** — everything silenced while you were away, recorded.
- **Quick-settings tile** — toggle Silent Mode without opening the app.
- **Stays on after reboot** — it stays on until you switch it off.

## How to install

1. Download `SilentMode.apk` from this repo (or from the website).
2. Allow install from unknown sources when your phone asks.
3. Open the app and grant the 2 permissions it asks for — **Do Not Disturb access** and **Notification access** — then tap the big button.

Requirements: Android 8.0 or newer. Free, no account needed.

## FAQ

- **Does it block calls too?** Yes, calls are silenced while Silent Mode is on.
- **Do alarms still ring?** Yes, alarms always ring.
- **Can I let one app through?** Yes, tap Allow on that app; its notifications appear silently while Silent Mode is on.

## How the APK was built

The APK was built without Gradle, using a manual pipeline: Kotlin sources compiled with `kotlinc`, converted to DEX with `d8`, packaged with `aapt2`, then zipaligned and signed. No Gradle, no Android Studio build.

## Website

This repo is a static website — `index.html` with inline CSS only, no build step and no external dependencies (no CDN, no web fonts, no analytics). Open `index.html` or serve the folder with any static file server.
