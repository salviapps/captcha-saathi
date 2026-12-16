# Captcha Saathi

An offline CAPTCHA reader for blind and low-vision Android users.

Captcha Saathi reads supported text CAPTCHAs aloud, including letters and numbers shown in an image. It helps you read and enter the code while leaving submission to you. It does not solve visual puzzles or complete "I'm not a robot" checks.

## Features

- Hear each character read aloud, with distinctions for uppercase letters, lowercase letters, and digits.
- Read supported CAPTCHA images on your device, including from a screenshot you select.
- Copy a recognized code or let the app enter it in the CAPTCHA field when supported. The app does not press Submit.
- Get spoken guidance in English or Hindi and hear expiry or change alerts when the app can detect them.

## Requirements

- Android 6.0 or later (API level 23).
- Captcha Saathi v1.3 (build 16).
- Reading directly from a screen capture requires Android 11 or later. On older supported versions, you can select a screenshot from inside the app.

## Download and install

1. From this repository's Releases section, open **Captcha Saathi v1.3**.
2. Under **Assets**, download `CaptchaSaathi-v1.3-universal.apk`. The ZIP and TAR.GZ archives are not the Android installer.
3. Open the APK on your phone and follow the Android install prompts. This is a sideloaded app, which means it is installed outside Google Play.
4. If Play Protect offers a scan, let it scan the file. Keep Play Protect on. If Android blocks installation, stop and ask for help.

## Accessibility setup

Open Captcha Saathi and choose **Turn on the service**. In Android Accessibility settings, select **Captcha Saathi** and switch the service on. If you see a separate accessibility shortcut switch, it is optional and does not turn on the service itself.

While the service is on, it can read text and controls in the active window, watch for CAPTCHA fields or changes, and capture the screen on supported versions of Android so it can read CAPTCHA images. It can speak instructions or enter the recognized code in a supported CAPTCHA field. You remain in control of submitting the form.

## Privacy

The app reads screen content on your phone to find and read the CAPTCHA. It does not save those screen captures. The APK includes its text recognition model and does not request Android's `INTERNET` permission. It can check network status, which is not the same as having Internet access.

The optional voice command feature can request microphone access. It uses Android's speech recognition service, which may process audio online depending on your phone's settings and whether an offline speech pack is available. You do not need to give microphone access to use the on-screen controls.

## Help and bug reports

Start with **Help** inside the app. To report an issue, open **Issues** in this repository and include your phone model, Android version, Captcha Saathi version, what you were trying to do, and what happened. GitHub issues are public. Do not include account details, passwords, verification codes, or screenshots with personal information.

## Version history

**v1.3 (build 16), December 2026:** First Captcha Saathi release on GitHub. Includes offline text CAPTCHA reading, spoken guidance, and tools for copying or entering recognized codes.

## License

All rights reserved for Captcha Saathi. This repository distributes the APK only. The application's source code is not included.

## Compatibility note

Captcha Saathi is an independent app and is not affiliated with Google. Some websites use CAPTCHAs the app cannot read, and recognition can be wrong. Check the spoken code before submitting.
