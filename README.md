<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/truverion-logo-dark.svg">
  <img src="assets/truverion-logo.svg" alt="Truverion" width="240">
</picture>

# Face Recognition and Liveness for Android

Register a face from the camera or a photo. Compare a live capture against a profile stored on the device, with an optional liveness check.

## Download the demo

**[Truverion-Face-Android.zip](https://drive.google.com/file/d/1wJN5RpoAIHCjyeAUD00BobmMXC_rEkdy/view?usp=sharing)**

Extract the ZIP and follow the setup steps below for Android.

[Platform guide](https://docs.truverion.tech/face-biometrics/face-recognition-sdk/mobile/android/sample-application) · [Requirements](#requirements) · [Setup](#setup) · [Walkthrough](#walkthrough) · [Support](#contact--support)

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

### Open the project

Use the extracted demo folder for the setup steps below.

### Install the SDK and run in Android Studio

1. Place the matching Core `libfacesdk/` Gradle module in the extracted project folder, next to `app/`.
2. Add a license issued for `tech.truverion.face.core` at `app/src/main/assets/license` without a file extension.
3. Open the extracted project folder in Android Studio. Set the **Gradle JVM** to JDK 17 and sync the project.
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

Contact us for SDK access, licensing, or help integrating this demo.

<img src="https://raw.githubusercontent.com/Truverion/Truverion-Face-Android-Demo/e74c1b44a332b7e7c030c1c26a53f0254d658169/assets/contact/email.svg" width="18" height="18" alt="">&nbsp; **Email** [contact@truverion.tech](mailto:contact@truverion.tech)  
<img src="https://raw.githubusercontent.com/Truverion/Truverion-Face-Android-Demo/e74c1b44a332b7e7c030c1c26a53f0254d658169/assets/contact/whatsapp.svg" width="18" height="18" alt="">&nbsp; **WhatsApp** [+1 (706) 254-1372](https://wa.me/17062541372)  
<img src="https://raw.githubusercontent.com/Truverion/Truverion-Face-Android-Demo/e74c1b44a332b7e7c030c1c26a53f0254d658169/assets/contact/telegram.svg" width="18" height="18" alt="">&nbsp; **Telegram** [@truverion](https://t.me/truverion)

[Demo documentation](https://docs.truverion.tech/face-biometrics/face-recognition-sdk/mobile/android/sample-application) · [Support request guide](https://docs.truverion.tech/resources-and-support/contact-and-support)

<img src="https://raw.githubusercontent.com/Truverion/Truverion-Face-Android-Demo/e74c1b44a332b7e7c030c1c26a53f0254d658169/assets/contact/website.svg" width="18" height="18" alt="">&nbsp; [Website](https://truverion.tech) · <img src="https://raw.githubusercontent.com/Truverion/Truverion-Face-Android-Demo/e74c1b44a332b7e7c030c1c26a53f0254d658169/assets/contact/linkedin.svg" width="18" height="18" alt="">&nbsp; [LinkedIn](https://www.linkedin.com/company/truverion) · <img src="https://raw.githubusercontent.com/Truverion/Truverion-Face-Android-Demo/e74c1b44a332b7e7c030c1c26a53f0254d658169/assets/contact/facebook.svg" width="18" height="18" alt="">&nbsp; [Facebook](https://www.facebook.com/share/1FbpXN8z6x/) · <img src="https://raw.githubusercontent.com/Truverion/Truverion-Face-Android-Demo/e74c1b44a332b7e7c030c1c26a53f0254d658169/assets/contact/x.svg" width="18" height="18" alt="">&nbsp; [X](https://x.com/Truverion)
