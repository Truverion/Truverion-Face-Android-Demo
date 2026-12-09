# Truverion Face for Android

Register faces from the camera or photo library, then match a live face against profiles stored on the device. Use the liveness-enabled mode to check the live capture during matching.

[Download the Truverion Face Android SDK](https://drive.google.com/file/d/1vB58P-U-HsG9s0uUhFQk4JC1wPwD4oMd/view?usp=sharing) · [Developer documentation](https://docs.truverion.tech)

## Requirements

- Android Studio with Android SDK Platform 33 and JDK 17.
- An ARM Android phone running Android 7.0 or later, with USB debugging enabled.
- The matching SDK and a license for `tech.truverion.face.core`.

## Run in Android Studio

1. Download the SDK. Place the matching Core `libfacesdk/` Gradle module in the repository root, next to `app/`.
2. Add a license issued for `tech.truverion.face.core` at `app/src/main/assets/license` without a file extension.
3. Open the repository root in Android Studio. Set the **Gradle JVM** to JDK 17 and sync the project.
4. Select your connected phone, run the **app** configuration, and allow camera access when prompted.

## Try the demo

1. Use **Open Camera** or **Choose a Photo** to register a face.
2. Use **Face Recognition** to match a live face against saved profiles, or **Liveness + Recognition** to check liveness during matching.
3. Tap **Match details** to review the comparison.

## Sample application walkthrough

![Home, face registration, live recognition, match results, and liveness-assisted matching](assets/Truverion-Face-Android-Branded-Walkthrough.jpg)

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Gradle sync cannot find the SDK | Check that the \`libfacesdk/\` module for this edition is in the project root layout described above. |
| Gradle download times out | Confirm your network can reach the Gradle distribution server and its redirects, then retry sync. |
| SDK activation fails | Check the license file location and confirm the license was issued for `tech.truverion.face.core`. |
