name: Build ASTRA AI PRO APK

on:
  workflow_dispatch:
  push:
    paths:
      - '.github/workflows/build-apk.yml'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Extract project
        run: |
          unzip ASTRA_AI_PRO_Android_Project.zip -d project

      - name: Build APK
        working-directory: project/ASTRA_AI_PRO_Android_Project
        run: |
          chmod +x gradlew
          ./gradlew assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: ASTRA-AI-PRO-APK
          path: project/**/app/build/outputs/apk/debug/app-debug.apk
