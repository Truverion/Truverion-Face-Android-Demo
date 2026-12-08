# Truverion Face for Android

Android demo for registering a face, identifying it against local profiles, and checking liveness during recognition. Registration works with the live camera or a photo. Face crops and templates are stored in the app's local SQLite database. The demo has no recognition server dependency.

[Download the Truverion Face Android SDK](https://drive.google.com/file/d/1vB58P-U-HsG9s0uUhFQk4JC1wPwD4oMd/view?usp=sharing)

## Sample application walkthrough

![Six Android screens showing the home screen, face registration, face recognition, recognition results, live liveness scoring, and the combined match result](assets/Truverion-Face-Android-Branded-Walkthrough.jpg)

## Run in Android Studio

1. Open this folder in Android Studio. Install Android SDK Platform 33 when prompted. In **Settings → Build, Execution, Deployment → Build Tools → Gradle**, choose a **JDK 17** Gradle JVM for the included Gradle 7.5 wrapper.
2. Place your Android SDK license at `app/src/main/assets/license` with no filename extension. The license must be issued for the Android application ID `tech.truverion.face.core` and be compatible with the included Core engine. Linux licenses and desktop engine files cannot be used in this app. A missing or invalid license is shown on the home screen and camera workflows remain disabled until activation succeeds.
3. Sync Gradle, connect an ARM Android phone running Android 7.0 or newer, and run the `app` configuration. Enable USB debugging on the phone for Android Studio deployment. The bundled engine has ARM64 and ARMv7 libraries.
4. Grant camera access and select **Open Camera** or **Choose a Photo**. Review the face preview and enter a profile name to register it. **Face Recognition** compares a face against saved profiles. **Liveness + Recognition** also applies the configured liveness threshold and shows the live score, including when there are no registered faces. Tap **Match details** for a confirmed match.

The engine and camera AARs are supplied by the original Android Core project. The launcher, application ID, screens, and documentation are branded for Truverion. The bundled Core SDK exposes head pose and liveness, while Pro-only face attributes require a compatible Pro SDK and license.

## If Gradle 7.5 times out

Android Studio downloads Gradle 7.5 automatically on first sync using the included Gradle Wrapper. First sync requires access to the Gradle distribution endpoint and its download redirects, Google Maven, Maven Central, and the Gradle Plugin Portal. If it times out, check the network or configure your proxy in Android Studio, then retry sync. Keep the HTTPS distribution URL in the shared project so it works across machines.

[Truverion documentation](https://docs.truverion.tech)
