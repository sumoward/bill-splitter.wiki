# Setup and Build

## Prerequisites

- **JDK 17**
- **Android SDK Platform 35** (`compileSdk = 35`, `targetSdk = 35`, `minSdk = 26` / Android 8.0+)
- **Android Build Tools 34.0.0**
- Gradle wrapper (downloads Gradle `8.10.2`, AGP `8.7.3`, Kotlin `2.0.21`)

## Build, Test, and Lint

```sh
./gradlew testDebugUnitTest assembleDebug lint
```

On Windows, run `gradlew.bat` instead of `./gradlew`. The debug APK is written to:
`app/build/outputs/apk/debug/app-debug.apk`

> **Note on `Launch-BillSplit.bat`:** This optional script is a local convenience launcher tied to a specific local AVD (`BillSplit_Galaxy_S24_Ultra`) and is not required for standard Android Studio or Gradle builds.

## Testing Without a Camera

On an emulator or device without a camera, open the **Snap** tab and tap **Demo** to load a sample receipt and exercise assignment, split math, history, and PNG/text export.

## Continuous Integration

`.github/workflows/android.yml` (**Android checks**) runs on pushes to `main` and all pull requests:

```sh
./gradlew --no-daemon --init-script .github/maven-central-mirror.init.gradle testDebugUnitTest assembleDebug lint
```