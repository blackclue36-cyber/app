lol (com.example.mywebapp) v1.0.0

Build the APK, pick one:

1. GitHub (no installs): push this folder to a new repository, open the Actions tab,
   run "Build APK", then download the "app-debug-apk" artifact.
2. Android Studio: File > Open this folder, wait for Gradle sync, then
   Build > Build APK(s). The file lands in app/build/outputs/apk/debug/.
3. Command line: JDK 17 + Android SDK + Gradle 8.9, then run: gradle assembleDebug

Your web files live in app/src/main/assets/www/. Edit them and rebuild to update the app.
The app serves them from https://appassets.androidplatform.net/ so fetch(), ES modules and localStorage work.

Play Store release: create a keystore, add a signingConfig to app/build.gradle, run gradle bundleRelease.
