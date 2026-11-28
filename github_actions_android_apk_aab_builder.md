name: Build Android APK & AAB (Free)

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build-android:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Setup Java 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Prepare Web Assets (www/index.html)
        run: |
          mkdir -p www
          cp IST_Alpha_Terminal.html www/index.html

      - name: Install Capacitor & Generate Android Project
        run: |
          npm install
          if [ ! -d "android" ]; then
            npx cap add android
          fi
          npx cap sync android

      - name: Enable Internet & Audio Permissions in AndroidManifest
        run: |
          MANIFEST="android/app/src/main/AndroidManifest.xml"
          if ! grep -q "android.permission.INTERNET" "$MANIFEST"; then
            sed -i 's/<application/<uses-permission android:name="android.permission.INTERNET" \/>\n    <application/' "$MANIFEST"
          fi

      - name: Build Debug APK & Release AAB
        run: |
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug bundleRelease

      - name: Upload Ready APK (Direct Phone Install)
        uses: actions/upload-artifact@v4
        with:
          name: IST-Alpha-Terminal-APK
          path: android/app/build/outputs/apk/debug/app-debug.apk

      - name: Upload Ready AAB (For Google Play Console)
        uses: actions/upload-artifact@v4
        with:
          name: IST-Alpha-Terminal-PlayStore-AAB
          path: android/app/build/outputs/bundle/release/app-release.aab