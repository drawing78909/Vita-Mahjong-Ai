
name: Build Vita Mahjong AI

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Extract project
        run: |
          unzip -q VitaMahjongAI_Android_Build_Project.zip -d unpacked

      - name: Build APK
        run: gradle -p unpacked/VitaMahjongAI assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: VitaMahjongAI-APK
          path: unpacked/VitaMahjongAI/app/build/outputs/apk/debug/app-debug.apk
