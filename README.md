# Forge fitness app (Android prototype)

The 27 Forge screens (01–27) as an installable Android app. The screens are the
clickable prototype from the Claude design, bundled offline in
`app/src/main/assets/index.html` and shown full screen in a WebView.
Buttons, tabs and back arrows move between screens, and the phone's Back button
steps back through them. The data on screen is the design's sample data.

## Build the APK in Android Studio

1. Unzip this folder and open it in Android Studio (File › Open › `ForgeFitness`).
2. Let Gradle sync finish. Android Studio downloads the Android SDK and Gradle if they are missing.
3. Choose Build › Build App Bundle(s) / APK(s) › Build APK(s).
4. When it finishes, click "locate". The file is `app/build/outputs/apk/debug/app-debug.apk`.
5. Copy it to your phone and open it to install. Android asks you to allow installs from that source the first time.

Or run on a phone that's connected by USB with debugging on: press Run (▶).

## From the command line

With the Android SDK installed (ANDROID_HOME set, or `sdk.dir` in `local.properties`):

    ./gradlew assembleDebug        # app/build/outputs/apk/debug/app-debug.apk
    ./gradlew assembleRelease      # app/build/outputs/apk/release/app-release.apk

The release build is signed with the debug key so it installs straight away.
Use your own keystore before publishing to the Play Store.

## Details

- Package: `com.forge.fitness`, app name "Forge", min Android 7.0 (API 24), target API 34.
- Portrait only. Works offline: Inter fonts and photos are bundled.
- To change the screens, edit `app/src/main/assets/index.html`, then rebuild.
