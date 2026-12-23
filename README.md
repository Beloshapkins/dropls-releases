<div align="center">

# Dropls

**Fast, private local Wi‑Fi file & folder transfer between Android, macOS, Windows, Linux, and Web**
No cloud · No compression · No accounts · TLS + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app)
[![Dropls Lite](https://img.shields.io/badge/Web_Lite-lite.dropls.app-2AABEE?style=flat-square)](https://lite.dropls.app/?mode=browser)
[![Latest Release](https://img.shields.io/badge/Release-dropls--2026--12--update-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/dropls-2026-12-update)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_Tauri_v2-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/dropls-2026-12-update)

**[English](#-english)** · **[Русский](#-русский)**

</div>

---

## 🇬🇧 English

### Latest Release — `dropls-2026-12-update`

All desktop versions (**macOS, Windows, Linux**) run on the native **Rust core (`dropls-core`) + Tauri v2** (~12–69 MB RAM, 1–3% idle CPU, tiny native installers).

| Platform | Version | Download / Store |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.50` | [Dropls-Mac-0.9.50-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-update/Dropls-Mac-0.9.50-arm64.dmg) (`7.4 MB`) |
| **Windows** (Windows 10/11 x64) | `0.9.43` | [Dropls-Windows-0.9.43-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-update/Dropls-Windows-0.9.43-x64-Setup.exe) (`4.4 MB`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.44` | [Dropls-Linux-0.9.44-amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-update/Dropls-Linux-0.9.44-amd64.deb) (`8.1 MB`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.36` | [Dropls-Android-0.9.36.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-update/Dropls-Android-0.9.36.apk) |
| **Checksums** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-update/SHA256SUMS.txt) |

#### What's new in this update
- **Double-click / double-tap empty area to clear clipboard (all platforms):** double-click (or double-tap on Android) anywhere on the empty canvas to dismiss clipboard content with a popping bubble burst — on by default, toggleable in **Settings → Clipboard**.
- **Android Background discovery (`0.9.36`):** new option under **Settings → Availability** keeps your phone discoverable while locked (even 24h+) with a faster-battery-drain note.
- **UI & localization fixes:** translated MCP status (`Ready · local to this computer`), pixel-centered dialog close cross across all desktops (including Windows), fixed macOS autostart & Local Network labels, and added EN translation for Linux launch-at-login.
- **Store updates:** fresh builds submitted to **Microsoft Store** (`0.9.43`) and **Snap Store** (`0.9.44`).

---

## 🇷🇺 Русский

### Актуальный релиз — `dropls-2026-12-update`

Все десктопные версии (**macOS, Windows и Linux**) работают на едином нативном ядре **`dropls-core` на Rust + Tauri v2** (~12–69 МБ ОЗУ в фоне, 1–3% CPU, компактные установщики).

| Платформа | Версия | Установщик / Магазин |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.50` | [Dropls-Mac-0.9.50-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-update/Dropls-Mac-0.9.50-arm64.dmg) (`7.4 МБ`) |
| **Windows** (Windows 10/11 x64) | `0.9.43` | [Dropls-Windows-0.9.43-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-update/Dropls-Windows-0.9.43-x64-Setup.exe) (`4.4 МБ`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.44` | [Dropls-Linux-0.9.44-amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-update/Dropls-Linux-0.9.44-amd64.deb) (`8.1 МБ`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.36` | [Dropls-Android-0.9.36.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-update/Dropls-Android-0.9.36.apk) |
| **Контрольные суммы** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-update/SHA256SUMS.txt) |

#### Что нового в этом обновлении
- **Сброс буфера двойным кликом / нажатием (все платформы):** двойной клик (или двойной тап на Android) по пустому месту экрана сбрасывает буфер обмена с лопающимися пузырьками — включено по умолчанию, выключается в **Настройки → Буфер обмена**.
- **Android «Обнаружение в фоне» (`0.9.36`):** новый переключатель в **Настройки → Доступность** удерживает телефон видимым при заблокированном экране (даже спустя сутки) с предупреждением о повышенном расходе батареи.
- **Исправления интерфейса и локализации:** переведён статус MCP на английский (`Ready · local to this computer`), отцентрирован крестик закрытия диалогов на всех десктопах (включая Windows), исправлены подписи автозапуска и локальной сети на macOS и английский перевод автозапуска на Linux.
- **Обновления в сторах:** свежие сборки отправлены в **Microsoft Store** (`0.9.43`) и **Snap Store** (`0.9.44`).
