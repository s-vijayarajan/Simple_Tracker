# Simple Tracker (Android via Capacitor)
Untested wrapper: the web app in www/index.html packaged as an Android app.

## Option A: build in the cloud (no local setup)
1. Create a GitHub repo and push this folder.
2. Open Actions > Build APK > Run workflow.
3. Download "simple-tracker-apk" and install app-debug.apk on your phone (allow "install unknown apps").

## Option B: build locally
Needs Node 18+, JDK 17, Android Studio/SDK.
    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk
