name: Build APK

on:
  push:
    branches: [main, master]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4

      - name: Unzip project
        run: |
          mkdir project
          for z in *.zip; do unzip -o "$z" -d project; done
          echo "PROJECT_DIR=$(dirname "$(find project -name package.json -not -path '*/node_modules/*' | head -n1)")" >> $GITHUB_ENV

      - name: Show app build marker
        run: grep -o "BUILD='v[0-9]*'" "$PROJECT_DIR/www/index.html" || echo "marker not found"

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21

      - uses: gradle/actions/setup-gradle@v4

      - name: Keep the same debug signing key between builds
        uses: actions/cache@v4
        with:
          path: ~/.android/debug.keystore
          key: aitlife-debug-keystore

      - name: Build
        working-directory: ${{ env.PROJECT_DIR }}
        run: |
          npm install
          npx cap add android
          cp -r icons/res/* android/app/src/main/res/
          printf '<?xml version="1.0" encoding="utf-8"?><resources><color name="ic_launcher_background">#0B0618</color></resources>' > android/app/src/main/res/values/ic_launcher_background.xml
          sed -i 's#<application#<uses-permission android:name="android.permission.VIBRATE"/>\n    <application#' android/app/src/main/AndroidManifest.xml
          npx cap sync android
          sed -i "s/versionCode [0-9]*/versionCode ${{ github.run_number }}/" android/app/build.gradle
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug --no-daemon

      - uses: actions/upload-artifact@v4
        with:
          name: AitLife-apk-${{ github.run_number }}
          path: ${{ env.PROJECT_DIR }}/android/app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
