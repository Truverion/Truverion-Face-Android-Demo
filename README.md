# Truverion Face for Android

Android demo for registering a face, identifying it against local profiles, and checking liveness during recognition. Registration works with the live camera or a photo. Face crops and templates are stored in the app's local SQLite database. The demo has no recognition server dependency.

[Download the Truverion Face Android SDK](https://drive.google.com/file/d/1vB58P-U-HsG9s0uUhFQk4JC1wPwD4oMd/view?usp=sharing) · [Developer documentation](https://docs.truverion.tech)

[Setup](#run-in-android-studio) · [Walkthrough](#sample-application-walkthrough) · [Try the demo](#try-the-demo)

## Sample application walkthrough

![Six Android screens showing the home screen, face registration, face recognition, recognition results, live liveness scoring, and the combined match result](assets/Truverion-Face-Android-Branded-Walkthrough.jpg)

## Requirements

- Android Studio with Android SDK Platform 33 and JDK 17.
- An ARM Android device running Android 7.0 or later.
- The matching Core SDK module and license.

## Run in Android Studio

1. Download the Core SDK and supply the matching `libfacesdk/` Gradle module at the project root. The camera AAR is included.
2. Open the project in Android Studio. Install Android SDK Platform 33 and select JDK 17 as the Gradle JVM.
3. Place your licensed SDK key at `app/src/main/assets/license` with no extension. Use a license issued for `tech.truverion.face.core`.
4. Sync Gradle, connect an ARM Android device with USB debugging enabled, and run the `app` configuration.

## Try the demo

1. Register a face using **Open Camera** or **Choose a Photo**.
2. Use **Face Recognition** to match against saved profiles or **Liveness + Recognition** to require a liveness check.
3. Open **Match details** to inspect the result.

## If Gradle 7.5 times out

Android Studio downloads Gradle 7.5 automatically on first sync using the included Gradle Wrapper. First sync requires access to the Gradle distribution endpoint and its download redirects, Google Maven, Maven Central, and the Gradle Plugin Portal. If it times out, check the network or configure your proxy in Android Studio, then retry sync. Keep the HTTPS distribution URL in the shared project so it works across machines.
