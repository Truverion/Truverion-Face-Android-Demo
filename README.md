<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/truverion-logo-dark.svg">
  <img src="assets/truverion-logo.svg" alt="Truverion" width="240">
</picture>

# Face Recognition and Liveness for Android

Register a face from the camera or a photo. Compare a live capture against a profile stored on the device, with an optional liveness check.

<p>
  <a href="https://drive.google.com/file/d/1vB58P-U-HsG9s0uUhFQk4JC1wPwD4oMd/view?usp=sharing"><img src="assets/readme/sdk-download.svg" width="156" height="38" alt="Download SDK"></a>
  &ensp;
  <a href="https://docs.truverion.tech/face-biometrics/face-recognition-sdk/mobile/android/sample-application"><img src="assets/readme/sample-guide.svg" width="202" height="38" alt="GitBook sample guide"></a>
</p>

[Features](#features) · [Requirements](#requirements) · [Setup](#setup) · [Sample application](#sample-application) · [Troubleshooting](#troubleshooting) · [Support](#contact--support)

## Features

- Enroll a face from the camera or photo library.
- Match against profiles stored on the device.
- Review liveness and match details.

## Requirements

| Item | Required for this sample |
| --- | --- |
| Build tools | Android Studio, SDK Platform 33, and JDK 17 |
| Test device | ARM Android phone running Android 7.0 or later, with USB debugging enabled |
| Application ID | `tech.truverion.face.core` |
| SDK and license | Use the SDK package for this sample and a license issued for the ID above. |

## Setup

### Get the source

```bash
git clone https://github.com/Truverion/Truverion-Face-Android-Demo.git
cd Truverion-Face-Android-Demo
```

### Install the SDK and run in Android Studio

1. Download the SDK. Place the matching Core `libfacesdk/` Gradle module in the repository root, next to `app/`.
2. Add a license issued for `tech.truverion.face.core` at `app/src/main/assets/license` without a file extension.
3. Open the repository root in Android Studio. Set the **Gradle JVM** to JDK 17 and sync the project.
4. Select your connected phone, run the **app** configuration, and allow camera access when prompted.

## Sample application

Launch the app and check the license status before starting the workflow.

| Workflow | Start here | What to look for |
| --- | --- | --- |
| Register a face | **Open Camera** or **Choose a Photo** | Save a reference face on the device. |
| Match a face | **Face Recognition** | Compare the live capture with registered profiles. |
| Check liveness and match | **Liveness + Recognition** | Apply the liveness threshold during recognition. |
| Review a match | **Match details** | See the captured and registered faces and the match result. |

### Walkthrough

![Home, face registration, live recognition, match results, and liveness-assisted matching](assets/Truverion-Face-Android-Branded-Walkthrough.jpg)

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Gradle sync cannot find the SDK | Check that the `libfacesdk/` module for this edition is in the project root layout described above. |
| Gradle download times out | Confirm your network can reach the Gradle distribution server and its redirects, then retry sync. |
| SDK activation fails | Check the license file location and confirm the license was issued for `tech.truverion.face.core`. |

## Next steps

- [Read the GitBook sample guide](https://docs.truverion.tech/face-biometrics/face-recognition-sdk/mobile/android/sample-application) for the platform walkthrough.
- [Check platform compatibility](https://docs.truverion.tech/get-started/platform-compatibility) before integrating the SDK.
- Explore the companion demo in [Face Pro for Android](https://github.com/Truverion/Truverion-Face-Pro-Android-Demo).

## Contact & Support

### Get SDK access

Need a demo package, native SDK files, or a license? Include the sample name and the application ID listed in [Requirements](#requirements).

<p>
  <a href="mailto:contact@truverion.tech?subject=SDK%20access%20%E2%80%94%20Face%20Recognition%20and%20Liveness%20for%20Android"><img src="assets/readme/request-sdk.svg" width="179" height="38" alt="Request SDK access"></a>
  &ensp;
  <a href="https://docs.truverion.tech/resources-and-support/license-options">License options →</a>
</p>

### Get technical help

For build, activation, or integration issues, share the first step that fails, your OS and device model, and the exact error message. Remove license keys and personal data from any logs.

<p>
  <a href="mailto:contact@truverion.tech?subject=Technical%20support%20%E2%80%94%20Face%20Recognition%20and%20Liveness%20for%20Android"><img src="assets/readme/technical-support.svg" width="207" height="38" alt="Email technical support"></a>
  &ensp;
  <a href="https://docs.truverion.tech/resources-and-support/contact-and-support">Support request guide →</a>
</p>

#### Direct channels

<p>
  <img src="assets/contact/email.svg" width="17" height="17" alt=""> <a href="mailto:contact@truverion.tech">contact@truverion.tech</a><br>
  <img src="assets/contact/whatsapp.svg" width="17" height="17" alt=""> <a href="https://wa.me/17062541372">WhatsApp · +1 (706) 254-1372</a><br>
  <img src="assets/contact/telegram.svg" width="17" height="17" alt=""> <a href="https://t.me/truverion">Telegram · @truverion</a>
</p>

<p>
  <a href="https://truverion.tech"><img src="assets/contact/website-circle.svg" width="28" height="28" alt="Truverion website"></a>
  &ensp;
  <a href="https://www.linkedin.com/company/truverion"><img src="assets/contact/linkedin-circle.svg" width="28" height="28" alt="Truverion on LinkedIn"></a>
  &ensp;
  <a href="https://www.facebook.com/share/1FbpXN8z6x/"><img src="assets/contact/facebook-circle.svg" width="28" height="28" alt="Truverion on Facebook"></a>
  &ensp;
  <a href="https://x.com/Truverion"><img src="assets/contact/x-circle.svg" width="28" height="28" alt="Truverion on X"></a>
</p>
