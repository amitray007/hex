# Hex for Android 11

This fork builds [Hex](https://github.com/anomalyco/hex)'s Android keyboard for Android 11 (API 30). Upstream Hex
needs Android 12 or later.

## Install

1. Open [Releases](https://github.com/amitray007/hex/releases) on the phone and download the newest
   `HexAndroid11-*.apk`.
2. Allow your browser to install unknown apps, then install the APK.
3. Open Hex, finish setup, and pick Hex as your keyboard.

The app is `ly.anoma.hex.preview`. It checks this fork's channel for updates and offers them in the app.

## What the patch changes

The `android-11` branch is upstream `dev` plus a small patch:

- `minSdk` is 30.
- Vibration uses the single `Vibrator` service on Android 11, where `VibratorManager` does not exist.
- Diagnostics reads the processor name only where Android 12's `Build.SOC_*` fields exist.
- The Android 14 subtype helpers carry `@RequiresApi(34)`.
- Dictation routes the microphone to a Bluetooth headset only on Android 12+, where `setCommunicationDevice` exists.
- The speech recognizer for apps opens the microphone as Hex on Android 11. Android 12+ opens it for the calling app.

## How releases happen

`.github/workflows/android-11.yml` runs every day and on demand:

1. It mirrors upstream `dev` to this fork's `dev`.
2. It merges upstream `dev` into `android-11`.
3. Lint fails the run when upstream code calls an API newer than Android 11.
4. It builds the APK, checks its version, `minSdk` and signing key, and pushes `android-11`.
5. It publishes a release tagged `android11-<build>` and updates `latest.json` on the `android-11-channel` branch.

A run with no new upstream commits publishes nothing. A failed run opens or updates the issue
"Android 11 build failed". Fix it on `android-11` and run the workflow again.

The build number is the commit count of `android-11`, so every release is newer than the one before it.

## Secrets

| Secret | Content |
| --- | --- |
| `SYNC_TOKEN` | Fine-grained token for this repository: Contents and Workflows read and write |
| `HEX_KEYSTORE_B64` | The signing keystore, base64 |
| `HEX_KEYSTORE_PASSWORD` | Its store and key password (alias `hex`) |

Keep the keystore. Android refuses an update signed with a different key.

Upstream's own workflows are turned off in this fork.
