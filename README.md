# Habit Tracker (Android)

This repository contains the Android WebView wrapper and the app's web interface in `app/src/main/assets/index.html`.

## Build an APK on GitHub

1. Create a GitHub repository and upload/push the contents of this folder (not the ZIP itself).
2. Push to `main` or `master`, or open **Actions → Android build → Run workflow**.
3. Open the completed workflow run and download the `habit-tracker-debug-apk` artifact.
4. Extract the artifact ZIP to get `app-debug.apk`. This is a debug APK for testing, not a Play Store release.

## Build locally

Open this folder in Android Studio (current stable version), allow Gradle sync, then select **Build → Build Bundle(s) / APK(s) → Build APK(s)**. The project uses Android Gradle Plugin 8.7.3, Gradle 8.9 and JDK 17.

## Google Play release signing

A signing keystore was present in the supplied archive with its password embedded in the build file. It has deliberately been removed because committing signing keys to GitHub is unsafe. Create a **new** upload keystore and keep it private. Never commit it. For a signed release build, set these environment variables before running `gradle assembleRelease`:

- `KEYSTORE_FILE` — path to your new `.jks` or `.keystore` file
- `KEYSTORE_PASSWORD` — keystore password
- `KEY_ALIAS` — key alias
- `KEY_PASSWORD` — key password

For GitHub Actions release signing, store the secrets in **Settings → Secrets and variables → Actions**. Add a base64-encoded keystore as `ANDROID_KEYSTORE_BASE64`, plus `KEYSTORE_PASSWORD`, `KEY_ALIAS`, and `KEY_PASSWORD`; decode it in a separate release workflow before running `gradle assembleRelease`. Do not put secret values in source files or workflow YAML.

## Before publishing

- Choose the final app name and confirm the application ID (`com.habit.tracker`). Changing the application ID after publishing creates a different app.
- Test the APK on real Android devices, especially notifications, file picking, backups/imports and offline behavior.
- Prepare a Play Store privacy policy, screenshots, feature graphic, app description, content rating and Data safety answers.
- The current project targets Android 14 (API 34); review and update target SDK requirements before Play Store submission.

## Project layout

- `app/src/main/assets/index.html` — app UI and logic
- `app/src/main/java/com/habit/tracker/MainActivity.java` — Android WebView wrapper and Android bridges
- `app/src/main/res/` — launcher icons and app theme
- `.github/workflows/android-build.yml` — automatic debug APK build
