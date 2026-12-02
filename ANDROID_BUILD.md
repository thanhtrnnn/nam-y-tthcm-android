# Nắm Ý — Tư tưởng Hồ Chí Minh (Android)

This Android wrapper bundles the Vite app into the APK. The TTHCM content is packaged locally, so study and practice work offline after installation. Progress is saved in WebView local storage on the device.

## Build with GitHub Actions
1. Open **Actions** → **Build TTHCM Android APK**.
2. Select **Run workflow**.
3. When complete, download the `nam-y-tthcm-apk` artifact and extract `app-debug.apk`.

## Build locally
Requirements: Node.js 22, JDK 17, Android SDK API 35 and Gradle 8.9.

```bash
npm ci
npm run build
mkdir -p android/app/src/main/assets/www
cp -R dist/. android/app/src/main/assets/www/
cd android && gradle assembleDebug
```

Output: `android/app/build/outputs/apk/debug/app-debug.apk`. Debug APKs are for testing; production distribution requires a release keystore.
