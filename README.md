# Qalqon

An Android app that finds SMS stealers and malicious APKs, made for people who are not technical.

**[Download the latest release](https://github.com/linverno-tm/qalqon-yangilanish/releases/latest)** · Android 7.0 or newer · free, no ads, no account

<p>
  <img src="docs/screenshots/danger.png" width="200" alt="Qalqon result screen in red: one dangerous app found, with a button to remove it">
  <img src="docs/screenshots/details.png" width="200" alt="Details screen listing what to do next and why the app was flagged">
  <img src="docs/screenshots/safe.png" width="200" alt="Qalqon result screen in green: nothing dangerous found, with safety tips below">
  <img src="docs/screenshots/cyrillic.png" width="200" alt="The same result screen with the interface switched to Uzbek Cyrillic">
</p>

<sub>Screenshots use demo data.</sub>

## The problem

In Uzbekistan, scammers send APK files over Telegram with names like "Photos", "Video" or "Wedding". Once installed, the app reads the SMS codes that banks send and passes them on. "Qalqon" is the Uzbek word for shield.

## What it does

- **Checks installed apps.** It looks for the pattern of an SMS stealer: access to SMS or notifications, Accessibility control, device administrator rights, a hidden icon, and an app that was installed by another unknown app.
- **Checks an APK before you install it.** Open the file from Telegram with Qalqon, or share it to Qalqon.
- **Explains the result.** Each result is marked dangerous, suspicious or safe, with the reasons and the steps to take next.
- **Is easy to read.** Large type, plain Uzbek, and a switch between Latin and Cyrillic.

## Install

1. Open the [latest release](https://github.com/linverno-tm/qalqon-yangilanish/releases/latest).
2. Download the file for your phone:

   | File | For |
   |---|---|
   | `Qalqon-<version>-arm64-v8a.apk` | Most phones |
   | `Qalqon-<version>-armeabi-v7a.apk` | Older 32-bit phones |
   | `Qalqon-<version>.apk` | Any phone, larger file. Choose this if you are not sure |

3. Open the file and allow the installation when Android asks.
4. Afterwards, turn "Install unknown apps" off again for the browser or messenger you used. Scammers rely on that permission.

Download Qalqon only from this page. If someone sends you a copy, do not open it.

### Check the file

GitHub shows a SHA-256 checksum next to every file on the release page. To compare it on a computer:

```powershell
Get-FileHash .\Qalqon-1.0.6.apk -Algorithm SHA256
```

```bash
sha256sum Qalqon-1.0.6.apk
```

## Privacy

Apps and files are analysed on the phone. Your SMS, app list and files are not uploaded. The app uses the internet only to look for its own updates in this repository.

## Permissions

| Permission | Why it is needed |
|---|---|
| See all installed apps | To check them |
| File access | To find APK files in storage |
| Internet | To download Qalqon updates |
| Install packages | To install those updates |
| Request app removal | To open Android's uninstall dialog for a dangerous app |
| Notifications | To show messages from the app |

Qalqon does not ask for permission to read SMS.

## Updates

The app checks `version.json` from the latest release. Before installing an update it verifies the SHA-256 checksum, the package name and the signing key.

## Limits

Qalqon scores apps by their behaviour and permissions, so it can miss a new kind of malware or flag a harmless app. It does not replace Google Play Protect. Keep Play Protect on.

If you have already entered a bank code or lost money, call your bank first and have the card blocked.

## About this repository

This repository holds signed releases, `version.json` and documentation. The source code is not public.

Found a false alarm, or an APK that Qalqon missed? [Open an issue](https://github.com/linverno-tm/qalqon-yangilanish/issues) with the app name and the Qalqon version. Please do not attach the APK.
