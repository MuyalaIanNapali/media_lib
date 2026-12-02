# Media Library

An Android media application backed by a Rust library for removing media metadata and encrypting media files.

The project combines a Kotlin/Jetpack Compose Android app with a Rust native library exposed through JNI. It supports secure media import, encrypted local storage, image decryption, and range-based audio/video playback.

## Features

- **Metadata removal** — detects supported media containers and removes supported metadata before encryption.
- **Media encryption** — encrypts images using an authenticated secretstream scheme and audio/video using chunked AES-256-CTR with per-chunk authentication.
- **Native Rust core** — performs file processing and cryptographic operations in Rust.
- **Android JNI interface** — exposes native encryption and decryption operations to Kotlin.
- **Encrypted local storage** — stores encrypted media files and their metadata locally using Room.
- **Secure media browsing** — provides a secure-folder interface for imported media.
- **Media playback** — uses AndroidX Media3/ExoPlayer with range-based decryption for audio and video.
- **Thumbnail support** — generates and caches media thumbnails.

## Project structure

```text
.
├── app/                         # Android application (Kotlin)
│   └── src/
│       ├── main/
│       │   ├── java/org/anon/mediaplayer/
│       │   │   ├── data/        # Crypto, storage, repositories, thumbnails
│       │   │   ├── domain/      # Models, repositories, use cases
│       │   │   ├── playback/    # Encrypted media playback
│       │   │   ├── di/          # Hilt dependency injection
│       │   │   └── ui/          # Compose screens and navigation
│       │   └── AndroidManifest.xml
│       └── androidTest/         # Android instrumentation tests
├── media_lib/                   # Rust native library
│   ├── src/
│   │   ├── crypto/              # Encryption, authentication, key handling
│   │   ├── strip/               # Media-container parsing and metadata removal
│   │   ├── media_processor/     # Media processing utilities
│   │   ├── jni_api.rs           # JNI bridge
│   │   ├── pipeline.rs         # Strip-and-encrypt pipeline
│   │   └── service.rs          # File-level media operations
│   ├── Cargo.toml
│   └── Cargo.lock
├── gradle/
├── build.gradle.kts
└── settings.gradle.kts
```

## Requirements

- Android Studio with support for the Android Gradle Plugin version configured by the project
- JDK 11 or a compatible JDK supported by the configured Android Gradle Plugin
- Android SDK (compile SDK 37; minimum Android API level 29)
- Rust toolchain with Rust 2024 edition support
- Android NDK and Rust Android targets when building the native library for Android

## Build and test

### Android application

Open the project in Android Studio, allow Gradle to sync, then build and run the `app` configuration.

You can also build from the project root:

```bash
./gradlew assembleDebug
```

Run Android unit tests:

```bash
./gradlew test
```

Run instrumentation tests on a connected device or emulator:

```bash
./gradlew connectedAndroidTest
```

### Rust library

From the `media_lib/` directory:

```bash
cd media_lib
cargo build
cargo test
```

The Rust crate is configured to produce both a dynamic library (`cdylib`) for JNI and a Rust library (`lib`) for Rust-side use and tests.

**Android native build note:** The repository contains the JNI implementation and Kotlin declarations, but does not include a Gradle task or script that builds the Rust crate for Android and packages the resulting shared libraries. Build the Rust library for the required Android ABIs and make the resulting `libmedia_lib.so` files available to the app's native library packaging before running the Android app.

## Native interface

The Kotlin `MediaLib` object loads the native library named `media_lib` and exposes these operations:

| Function | Purpose |
| --- | --- |
| `nativeStripAndEncrypt` | Removes supported metadata, encrypts the media file, and returns its media key. |
| `nativeDecrypt` | Decrypts an encrypted image into memory. |
| `nativeReadMedia` | Decrypts a requested plaintext byte range from an encrypted audio/video file. |

Native errors are surfaced to Kotlin as `MediaLibException` instances.

## Dependencies

The Android app uses Jetpack Compose, AndroidX Room, AndroidX Media3/ExoPlayer, Hilt, Navigation Compose, and Coil.

The Rust library uses:

- `dryoc` — cryptographic primitives
- `aes` and `ctr` — AES-CTR encryption
- `hmac` and `sha2` — message authentication and hashing
- `hkdf` — key derivation
- `jni` — Java Native Interface bindings
- `rand` — random number generation
- `thiserror` — error handling

## Project status and security

This repository includes both the Android application and its Rust media-processing library. Review the supported media formats and current implementation before relying on it in another application.

**Security notice:** The presence of encryption does not by itself establish that the application is production-ready or independently audited. Have the cryptographic design, metadata-stripping behavior, key management, and native integration reviewed and tested before using the project to protect sensitive media.

## License

This project is licensed under the [MIT License](LICENSE).
