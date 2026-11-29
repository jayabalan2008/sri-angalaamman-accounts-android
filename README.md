# Sri Angalaamman Accounts — Android

An Android wrapper for the shop's bilingual daily accounts app. The HTML, CSS, and JavaScript are bundled inside the APK, so the app does not need Netlify to open. Android's speech input is used for Tamil and English expense entry.

## Build

Open this folder in Android Studio and let Gradle sync. Install Android SDK Platform 36 and Build Tools 36.0.0 if prompted. Build with **Build → Build Bundle(s) / APK(s) → Build APK(s)**. The debug APK is created at `app/build/outputs/apk/debug/app-debug.apk`.

## Before building

The login values are intentionally placeholders in `app/src/main/assets/index.html`. Set the intended values locally before building, and do not commit real passwords. This client-side login is only a prototype; it is not secure authentication.

## Current data behavior

Records are stored on each phone separately. A shared online database and secure account service are still needed for the cashier and owner to share records.

## Build versions

- Android Gradle Plugin 9.5.3
- Gradle 9.6.0
- AndroidX WebKit 1.18.0
- Minimum Android API 24
- Compile SDK 36
