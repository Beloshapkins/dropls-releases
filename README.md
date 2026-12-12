# Dropls

Pair your devices once. Send files between Android, Mac, Windows, Linux, and Web without confirming every transfer — even without internet.

[**Android APK (0.9.28)**](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-offline-hotspot/Dropls-Android-0.9.28.apk) · [**macOS DMG (0.9.33)**](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-offline-hotspot/Dropls-Mac-0.9.33-arm64.dmg) · [**Windows EXE (0.9.31)**](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-offline-hotspot/Dropls-Windows-0.9.31-x64-Setup.exe) · [**Linux DEB (0.9.21)**](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-offline-hotspot/Dropls-Linux-0.9.21-amd64.deb) · [**Dropls Lite (Web PWA)**](https://lite.dropls.app/?mode=browser)

**Drop it. Please.**  
**Fewer steps. More life.**

I use Dropls every day. I wanted to spend less time moving files between my devices. On a Mac, Windows, or Linux computer, I can drop a folder onto a device bubble and get back to what I was doing. If you shoot on Android, Dropls can send new clips to a paired computer while you keep filming.

Dropls sends files and folders between Android, macOS, Windows, Linux, and Web over your local network — no account, no cloud upload, and no internet required. Available in English and Russian. Originally released as LocalDrop.

[Latest release (Dec 2026)](https://github.com/Beloshapkins/dropls-releases/releases/tag/dropls-2026-12-offline-hotspot) · [Dropls Lite Web](https://lite.dropls.app/?mode=browser) · [Telegram Mini App](https://t.me/DroplsLiteBot) · [Official website](https://dropls.app) · [Instagram @dropls.app](https://www.instagram.com/dropls.app/)

## Latest update — December 12, 2026 (Offline LAN, Hotspot & Full Linux)

Android **0.9.28** · macOS **0.9.33** · Windows **0.9.31** · Linux **0.9.21** · Web **Dropls Lite**

- **Offline LAN & phone hotspot:** devices discover each other and transfer files over local Wi-Fi and mobile hotspots (UDP beacon on port `59316`) even with no internet access.
- **Full Linux release (0.9.21, Ubuntu/Debian x64 DEB):** complete feature parity — visibility toggle, favorites, bubble colors, RU/EN UI, corporate network, Ubuntu app menu icon, and smooth bubble animations.
- **Updates card & WEB badge (all platforms):** quick Updates & Downloads shortcut at the top of Settings; Dropls Lite bubbles now clearly distinguish **WEB** vs Telegram peers.
- **Android TV (0.9.28):** 16:9 Leanback TV banner with the Dropls logo and title.
- **UI fixes (Windows 0.9.31 & Linux 0.9.21):** fixed jumping and duplicate device bubbles and improved Android ↔ Windows discovery.

[Release notes, installers & SHA-256 checksums](https://github.com/Beloshapkins/dropls-releases/releases/tag/dropls-2026-12-offline-hotspot)

## Downloads

| Platform | Version | Requirements | Installer |
| --- | --- | --- | --- |
| Web / iPhone / Any | Lite (PWA) | Chrome or Safari on Wi-Fi | [Open lite.dropls.app](https://lite.dropls.app/?mode=browser) |
| Android | 0.9.28 | Android 10 or later (incl. Android TV) | [APK](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-offline-hotspot/Dropls-Android-0.9.28.apk) |
| Mac | 0.9.33 | macOS 13 or later, Apple silicon | [DMG](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-offline-hotspot/Dropls-Mac-0.9.33-arm64.dmg) |
| Windows | 0.9.31 | Windows 10 or 11, x64 | [EXE](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-offline-hotspot/Dropls-Windows-0.9.31-x64-Setup.exe) |
| Linux | 0.9.21 | Ubuntu / Debian x64 | [DEB](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-offline-hotspot/Dropls-Linux-0.9.21-amd64.deb) |

## Pair once. Send whenever you need.

Compare the pairing code on both screens the first time you connect two devices. Dropls remembers them as trusted devices. After that, send as many files or folders as you need between them. There’s no approval prompt for each send or receive.

### Send your first file from Android to Mac

Open Dropls on both devices on the same local network. Pick a file on Android and tap your Mac. Check that the pairing code matches on both screens. Once paired, the two devices can send and receive files without another approval prompt.

![Illustrated guide to the first Android-to-Mac transfer in Dropls](dropls-first-transfer.gif)

## What you can do with Dropls

- **Send a whole project folder.** On Mac or Windows, drop the folder onto the receiving device’s bubble. Dropls keeps the folder structure and shows one progress bar for the transfer.
- **Keep filming while clips go to your Mac.** Turn on camera auto-upload on Android and choose your paired Mac. When the Mac is reachable on the same network, new camera photos and videos arrive in its receive folder. A separate editing agent can watch that folder and turn the clips into a draft Story for you to review.
- **Back up the folders you work in every day.** Pair your devices once. Whenever you want a backup, drop the folder onto the receiving device’s bubble in Dropls on Mac or Windows. The folder arrives with its structure intact.
- **Get a build onto your test phone.** On Mac or Windows, connect Dropls to an MCP client. After a build, ask your agent to send the APK you choose to your paired Android phone and report when it arrives.

![Dropls demo showing a folder transfer from Windows to Mac](dropls-drag-and-drop.gif)

## Previous updates

- **Android 0.9.11 (Nov 27, 2026):** camera upload selection (photos only, videos only, or both) and full EN/RU localization for camera upload controls.
- **Android 0.9.9 · macOS 0.9.8 · Windows 0.9.8 (Nov 18, 2026):** energy saving mode, improved background discovery, and dark mode contrast fixes.

## Send your first file

1. Install and open Dropls on both devices (or open [lite.dropls.app](https://lite.dropls.app/?mode=browser) in your browser). Connect them to the same local network.
2. On the sending device, choose a file and tap or click the receiving device.
3. When pairing for the first time, compare the code on both screens and confirm that it matches.
4. Open the received file on the other device.

## Early builds

Android uses a debug-signed APK installed outside Google Play. The Mac build uses a local signature and is not notarized. The Windows installer has no Authenticode signature. Your device may show an installation warning. Download only from the official release page and use the SHA-256 checksums to verify the files.

## Feedback

If a transfer stalls, tell me which devices and OS versions you used, and whether the issue happened during discovery, pairing, or transfer. [Contact the creator](https://t.me/beloshapkins).

Dropls is proprietary software developed and maintained by its creator. This repository distributes installers and user documentation. All rights reserved.
