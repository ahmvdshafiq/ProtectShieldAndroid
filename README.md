# Protect Shield — Android Project

## Build Executable APK
1. Open this folder (`ProtectShieldAndroid`) in **Android Studio**.
2. Download a quantized NSFW classifier model (`nsfw_mobilenet_v3.tflite`) and place it inside `app/src/main/assets/`.
3. Connect an Android device (API 26+) or start an emulator.
4. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)** (or run `./gradlew assembleDebug` in terminal).
5. Install the generated executable APK from `app/build/outputs/apk/debug/app-debug.apk`.
