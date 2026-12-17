# Wallet App — Expo Mobile

This is the Expo React Native mobile client for the Wallet expense tracker.

## Run locally

```bash
npm install
npx expo start
```

## Build an Android APK with GitHub Actions

The repository includes **Build Wallet App Android APK** under GitHub Actions. It runs Expo prebuild and Gradle on GitHub-hosted runners, then uploads an installable debug APK named `wallet-app-debug-apk`.

1. Open the repository's Actions tab.
2. Select **Build Wallet App Android APK**.
3. Open a successful run and download the `wallet-app-debug-apk` artifact.
4. Extract the ZIP and install `app-debug.apk` on an Android device.

The artifact is retained for 14 days. This debug APK is for testing, not a Play Store release.

## Backend and authentication

The mobile app uses Clerk and a backend API. A successful APK compilation does not configure those services. Set the required environment variables and deploy/configure the backend separately for sign-in and transaction features to work correctly.
