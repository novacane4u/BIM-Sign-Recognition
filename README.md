# BIM Sign Recognition

Recognise selected Bahasa Isyarat Malaysia (BIM) hand signs on an Android phone. This page hosts Android downloads and instructions.

**[Download v1.2.1 for Android](https://github.com/novacane4u/BIM-Sign-Recognition/releases/download/v1.2.1/BIM-Sign-Recognition-v1.2.1.apk)** · [Release notes and checksum](https://github.com/novacane4u/BIM-Sign-Recognition/releases/tag/v1.2.1)

## Install

1. On Android 8.0 or newer, download the APK above.
2. Open the downloaded file. If Android asks, allow the browser or file manager to install this app only if you trust the download. You can revoke that permission afterwards.
3. Start BIM Sign Recognition and grant camera access for live recognition.

If you use an Android Studio debug build, export any saved test sessions before uninstalling it. The release uses a different signing key. Uninstalling clears local app data.

## Use the app

- **Start Recognition** opens the front camera. Hold one sign steady for about a second to enter it. Lower your hand between repeated signs.
- **Browse Sign Library** shows examples for 26 letters, 11 numbers and seven words.
- **Testing Mode** records prompted attempts and processing times on the device. Export results as CSV from a saved session.
- **Exit app** closes the app from the home screen.

A and 10 are entered automatically after a steady hold. V/2 and O/0 offer a choice when starting a new entry. During spelling or number entry, check the suggested label and use the correction button if needed.

This learning prototype classifies one hand at a time. It can make mistakes, especially with similar poses. It does not interpret continuous signing.

## Verify the download

The signed Android installer is the file ending in **.apk**. The automatic GitHub source archives contain only the public download page. A SHA-256 checksum is available with the release.
