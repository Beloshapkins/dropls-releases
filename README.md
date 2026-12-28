<div align="center">

# Dropls

**Fast, private local Wi‑Fi file & folder transfer between Android, macOS, Windows, Linux, and Web**
No cloud · No compression · No accounts · TLS + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app)
[![Latest Release](https://img.shields.io/badge/Release-v0.9.58-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.58)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_GPUI-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.58)

**[English](#-english)** · **[Русский](#-русский)**

</div>

---

## 🇬🇧 English

### Latest Release — `v0.9.58`

All desktop versions (**macOS, Windows, Linux**) run on the unified native **Rust core (`dropls-core`) + GPUI** (Metal / DirectX / Vulkan — instant launch, 60 FPS, no WebView).

| Platform | Version | Download / Store |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.58` | [Dropls-Mac-0.9.58-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.58/Dropls-Mac-0.9.58-arm64.dmg) (`12 MB`) |
| **Windows** (Windows 10/11 x64) | `0.9.53` | [Dropls-Windows-0.9.53-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.58/Dropls-Windows-0.9.53-x64-Setup.exe) (`7.9 MB`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.51` | [Dropls_0.9.51_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.58/Dropls_0.9.51_amd64.deb) (`13 MB`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.50` | [Dropls-Android-0.9.50.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/android-v0.9.50/Dropls-Android-0.9.50.apk) (`23 MB`) · [Release `android-v0.9.50` ↗](https://github.com/Beloshapkins/dropls-releases/releases/tag/android-v0.9.50) (Obtainium / APKUpdater) |
| **Checksums** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.58/SHA256SUMS.txt) |

#### What's new in `v0.9.58`
- **macOS (`0.9.58`):** full-bleed Dock icon without the gray macOS Tahoe squircle border.
- **Android (`0.9.50`):** fixed History bottom-sheet swipe-to-dismiss (added dedicated `×` close button, fixed header outside `LazyColumn`), full English localization of file sizes (`KB/MB/GB/B`) and error messages in History, plus unified vivid Desktop palette & icons.
- **Smooth 60 FPS on all desktops:** cached autostart status instead of polling `reg.exe` on Windows UI thread, capped background glow blur, and paused stage ticks while modals are open.
- **Full incoming receive animation (macOS / Windows / Linux):** particle stream from sender to center, breathing halos, 360° glowing progress arc, live `%` & `MB/s`, and center completion shockwave.
- **Auto-backup, Share & History reliability:** peer matching by fingerprint, persisted snapshots across restarts, actionable error messages with **Retry now**, Share window activation, and clean History row wrapping.

---

## 🇷🇺 Русский

### Актуальный релиз — `v0.9.58`

Все десктопные версии (**macOS, Windows и Linux**) работают на едином нативном ядре **`dropls-core` на Rust + GPUI** (Metal / DirectX / Vulkan — мгновенный запуск, 60 FPS, без WebView).

| Платформа | Версия | Установщик / Магазин |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.58` | [Dropls-Mac-0.9.58-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.58/Dropls-Mac-0.9.58-arm64.dmg) (`12 МБ`) |
| **Windows** (Windows 10/11 x64) | `0.9.53` | [Dropls-Windows-0.9.53-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.58/Dropls-Windows-0.9.53-x64-Setup.exe) (`7.9 МБ`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.51` | [Dropls_0.9.51_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.58/Dropls_0.9.51_amd64.deb) (`13 МБ`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.50` | [Dropls-Android-0.9.50.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/android-v0.9.50/Dropls-Android-0.9.50.apk) (`23 МБ`) · [Релиз `android-v0.9.50` ↗](https://github.com/Beloshapkins/dropls-releases/releases/tag/android-v0.9.50) (Obtainium / APKUpdater) |
| **Контрольные суммы** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.58/SHA256SUMS.txt) |

#### Что нового в `v0.9.58`
- **macOS (`0.9.58`):** обновлённая full-bleed иконка в Доке без серой рамки на macOS Tahoe.
- **Android (`0.9.50`):** исправлено закрытие шторки «Истории» свайпом вниз (добавлена кнопка `×`, шапка вынесена над списком), полная английская локализация размеров (`KB/MB/GB/B`) и ошибок в истории, единый насыщенный стиль с десктопом.
- **Плавные 60 FPS на всех десктопах:** кэширование статуса автозапуска вместо синхронного опроса `reg.exe` в потоке UI на Windows, ограниченный blur фонового свечения и пауза тиков сцены под модалками.
- **Полная анимация приёма (macOS / Windows / Linux):** поток частиц от отправителя к центру, дыхание ореолов, дуга прогресса 360°, `%` и `МБ/с` в центральном круге и ударная волна при завершении.
- **Надёжность автобэкапа, «Поделиться» и «Истории»:** сопоставление устройств по отпечатку, сохранение снимков между перезапусками, понятные ошибки с кнопкой **«Повторить сейчас»**, активация окна при «Поделиться» и аккуратный перенос длинных имён в «Истории».
