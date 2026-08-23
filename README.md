<p align="center">
  <img src="app/src/main/ic_launcher-playstore.png" width="120" alt="Upload Locket app icon" />
</p>

<h1 align="center">Upload Locket</h1>

<p align="center">
  <strong>Upload, revisit, and save Locket moments from an Android phone.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-13%2B-3DDC84?logo=android&logoColor=white" alt="Android 13 or newer" />
  <img src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin 2.0.21" />
  <img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white" alt="Jetpack Compose and Material 3" />
  <a href="https://github.com/dqez/uplocket/actions/workflows/release.yml"><img src="https://github.com/dqez/uplocket/actions/workflows/release.yml/badge.svg" alt="Release APK workflow" /></a>
  <a href="https://github.com/dqez/uplocket/releases/latest"><img src="https://img.shields.io/github/v/release/dqez/uplocket?label=download&color=F5A623" alt="Latest release" /></a>
</p>

> [!IMPORTANT]
> Upload Locket is an independent, unofficial client. It is not affiliated with or endorsed by Locket, and compatibility may change when Locket or Firebase endpoints change.

## Overview

Upload Locket is a lightweight Android client for posting photos and videos to Locket without capturing them in the official app. It also provides an authenticated history browser, daily memory boards, and private offline favorites.

The app uses Jetpack Compose with a small MVVM architecture. Firebase Authentication, Firebase Storage, Firestore history, and Locket operations are performed through REST APIs; the Firebase Android SDK is not used.

## Features

### Upload

- Pick photos and videos through Android's system document picker.
- Crop photos to a square with pan and pinch-to-zoom controls.
- Preview, trim, square-crop, and mute videos before export.
- Upload videos through a cancellable foreground service with progress notifications.
- Add standard Locket captions to both photos and videos.
- Detect supported Motion Photos and choose one of three outputs:
  - **Video + photo** — full embedded video followed by a 2.5-second still.
  - **Video** — embedded video only.
  - **Photo** — still image only.

### Moments

- Browse account history in a three-column grid.
- Filter moments by author, including a dedicated **Mine** option.
- Open a vertically paged detail viewer from any tile.
- Autoplay the visible video while keeping adjacent pages lightweight.
- View captions, timestamps, authors, view counts, and viewer profiles.
- Refresh history explicitly and fall back to locally cached history metadata when available.

### Memories and favorites

- Get a four-tile memory board that is selected deterministically for each day.
- Shuffle the board or choose a different author for each tile.
- Heart a photo or video to download a private offline copy.
- Browse saved moments by author even without a network connection.
- Protect the Heart tab with biometrics or the device screen lock.

### Account and UI

- Restore sessions with Firebase refresh tokens.
- Show the active account avatar and provide one-tap logout.
- Navigate between Home, Grid, Memories, and Heart with a floating liquid-glass bottom bar.
- Support edge-to-edge layouts on Android 13 and newer.

## Install

1. Download the newest APK from [GitHub Releases](https://github.com/dqez/uplocket/releases/latest).
2. Allow installation from the browser or file manager when Android asks.
3. Install the APK and sign in with your Locket email and password.

The minimum supported version is Android 13 (API 33).

## Usage

1. Sign in with an existing Locket account.
2. On **Home**, choose a photo or video.
3. Adjust the crop, trim, audio, Motion Photo mode, and caption as needed.
4. Tap **Upload** and keep the video notification enabled for long-running video exports.
5. Use **Grid** to browse history, **Memories** for the daily board, and **Heart** for offline saves.

## Build from source

### Prerequisites

- JDK 21 (the version used by the release workflow).
- Android SDK Platform 36.
- Android Studio or a command-line Android SDK installation.
- An SDK path configured by Android Studio or in `local.properties`.

Clone the repository:

```bash
git clone https://github.com/dqez/uplocket.git
cd uplocket
```

Build a debug APK on macOS or Linux:

```bash
./gradlew assembleDebug
```

Build on Windows PowerShell:

```powershell
.\gradlew.bat assembleDebug
```

The APK is written to:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Verification

Run the local JVM test suite, compile the instrumentation tests, and run Android lint:

```bash
./gradlew testDebugUnitTest assembleDebugAndroidTest lint
```

With an Android 13+ device or emulator attached:

```bash
./gradlew connectedDebugAndroidTest
```

Use `gradlew.bat` instead of `./gradlew` on Windows.

## Architecture

```text
Compose screens
    -> ViewModels
    -> Repositories
    -> Firebase Auth / Storage / Firestore REST + Locket REST APIs

Video editor
    -> Media3 preview and Transformer export
    -> foreground upload service
```

Key source areas:

| Path | Responsibility |
|---|---|
| `app/src/main/java/com/dqez/uploadlocket/ui/` | Compose screens, theme, and ViewModels |
| `app/src/main/java/com/dqez/uploadlocket/data/api/` | Firebase and Locket REST clients |
| `app/src/main/java/com/dqez/uploadlocket/data/repository/` | Auth, upload, history, cache, memories, and favorites logic |
| `app/src/main/java/com/dqez/uploadlocket/service/` | Foreground video export and upload lifecycle |
| `app/src/main/java/com/dqez/uploadlocket/util/` | Image, video, Motion Photo, crop, and token utilities |
| `app/src/test/` | JVM unit and Robolectric tests |
| `app/src/androidTest/` | Compose and device instrumentation tests |

## Tech stack

| Area | Technology |
|---|---|
| Language and build | Kotlin 2.0.21, AGP 9.0.1, Gradle 9.1 |
| Android | minSdk 33, targetSdk 36, compileSdk 36 |
| UI | Jetpack Compose, Material 3, Coil |
| Media | AndroidX Media3 ExoPlayer, Transformer, Effect, and Inspector |
| Networking | OkHttp 4.12.0 |
| Serialization | kotlinx.serialization 1.6.3 |
| Security | Android Keystore and EncryptedSharedPreferences |
| Tests | JUnit 4, Robolectric, MockWebServer, Kotest, Compose UI Test |

## Permissions and local data

| Permission | Why it is used |
|---|---|
| Internet | Authentication, history, uploads, and Locket API calls |
| Notifications | Progress and cancellation controls for foreground video uploads |
| Foreground service | Reliable video processing and upload outside the active screen |
| Biometrics | Unlock the Heart tab with biometrics or device credentials |

The app does not request broad photo or video library permissions; media selection is delegated to Android's picker. Authentication tokens are stored with `EncryptedSharedPreferences` backed by Android Keystore. Hearted media is stored per account in the app's private no-backup directory and remains there until it is unhearted or the app's data is cleared.

Never commit passwords, tokens, upload URLs, keystores, or local credential files to this repository.

## Known limitations

- Android 12 and older are not supported.
- Upload, fresh history, view counts, and profile details require a network connection.
- The app depends on service contracts that are not guaranteed for third-party clients.
- Device-specific Motion Photo formats may vary; test important media on the target device before relying on the exported result.

## Contributing

Issues and focused pull requests are welcome. Keep changes small, preserve the existing Firebase/Locket request contracts, and run the verification commands above before submitting a change.

## License

This repository does not currently include a formal open-source license. Upload Locket is provided as-is and is not affiliated with Locket.
