
name: Gerar APK Sala do Futuro

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Baixar projeto
        uses: actions/checkout@v4

      - name: Preparar Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Preparar Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'

      - name: Preparar Android SDK
        run: |
          echo "$ANDROID_HOME/cmdline-tools/16.0/bin" >> $GITHUB_PATH
          yes | sdkmanager --licenses
          sdkmanager --sdk_root="$ANDROID_HOME" \
            "platforms;android-35" \
            "build-tools;35.0.0"

      - name: Extrair projeto
        run: |
          unzip -o SalaDoFuturo_Projeto_Android.zip -d .

      - name: Compilar APK
        run: |
          cd SalaDoFuturo
          gradle assembleDebug

      - name: Disponibilizar APK
        uses: actions/upload-artifact@v4
        with:
          name: Sala-do-Futuro-APK
          path: SalaDoFuturo/app/build/outputs/apk/debug/app-debug.apk
# mdzinn-script
um script da sala do futuro
