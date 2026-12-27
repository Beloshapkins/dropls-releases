<div align="center">

# Dropls

**Fast, private local Wi‑Fi file & folder transfer between Android, macOS, Windows, Linux, and Web**
No cloud · No compression · No accounts · TLS + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app)
[![Latest Release](https://img.shields.io/badge/Release-v0.9.57-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.57)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_GPUI-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.57)

**[English](#-english)** · **[Русский](#-русский)**

</div>

---

## 🇬🇧 English

### Latest Release — `v0.9.57`

All desktop versions (**macOS, Windows, Linux**) run on the unified native **Rust core (`dropls-core`) + GPUI** (Metal / DirectX / Vulkan — instant launch, 60 FPS, no WebView).

| Platform | Version | Download / Store |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.57` | [Dropls-Mac-0.9.57-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.57/Dropls-Mac-0.9.57-arm64.dmg) (`12 MB`) |
| **Windows** (Windows 10/11 x64) | `0.9.53` | [Dropls-Windows-0.9.53-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.57/Dropls-Windows-0.9.53-x64-Setup.exe) (`7.9 MB`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.51` | [Dropls_0.9.51_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.57/Dropls_0.9.51_amd64.deb) (`13 MB`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.48` | [Dropls-Android-0.9.48.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.57/Dropls-Android-0.9.48.apk) (`23 MB`) |
| **Checksums** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.57/SHA256SUMS.txt) |

#### What's new in `v0.9.57`
- **Smooth 60 FPS on all desktops:** cached autostart status instead of polling `reg.exe` on Windows UI thread, capped background glow blur, and paused stage ticks while modals are open.
- **Full incoming receive animation (macOS / Windows / Linux):** particle stream from sender to center, breathing halos, 360° glowing progress arc, live `%` & `MB/s`, and center completion shockwave.
- **Auto-backup & History reliability:** peer matching by fingerprint, persisted snapshots across restarts, actionable error messages with **Retry now**, and clean History row wrapping.
- **Unified Android visual design (`0.9.48`):** matched Desktop vivid palette, crisp vector icons, 2-layer radial stage glow, and peer bubble halos.
- **Full RU/EN localization & Share window activation** across all platforms, plus clean `Dropls` executable metadata on Windows.

---

## 🇷🇺 Русский

### Актуальный релиз — `v0.9.57`

Все десктопные версии (**macOS, Windows и Linux**) работают на едином нативном ядре **`dropls-core` на Rust + GPUI** (Metal / DirectX / Vulkan — мгновенный запуск, 60 FPS, без WebView).

| Платформа | Версия | Установщик / Магазин |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.57` | [Dropls-Mac-0.9.57-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.57/Dropls-Mac-0.9.57-arm64.dmg) (`12 МБ`) |
| **Windows** (Windows 10/11 x64) | `0.9.53` | [Dropls-Windows-0.9.53-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.57/Dropls-Windows-0.9.53-x64-Setup.exe) (`7.9 МБ`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.51` | [Dropls_0.9.51_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.57/Dropls_0.9.51_amd64.deb) (`13 МБ`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.48` | [Dropls-Android-0.9.48.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.57/Dropls-Android-0.9.48.apk) (`23 МБ`) |
| **Контрольные суммы** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.57/SHA256SUMS.txt) |

#### Что нового в `v0.9.57`
- **Плавные 60 FPS на всех десктопах:** кэширование статуса автозапуска вместо синхронного опроса `reg.exe` в потоке UI на Windows, ограниченный blur фонового свечения и пауза тиков сцены под модалками.
- **Полная анимация приёма (macOS / Windows / Linux):** поток частиц от отправителя к центру, дыхание ореолов, дуга прогресса 360°, `%` и `МБ/с` в центральном круге и ударная волна при завершении.
- **Надёжность автобэкапа и «Истории»:** сопоставление устройств по отпечатку, сохранение снимков между перезапусками, понятные ошибки с кнопкой **«Повторить сейчас»** и аккуратный перенос длинных имён в «Истории».
- **Единый стиль Android (`0.9.48`):** насыщенная палитра десктопа без серого `surfaceTint`, обновлённые векторные иконки, 2-слойное свечение фона и ореолы пузырьков.
- **Полная локализация RU/EN и активация окна при «Поделиться»** на всех платформах, а также чистые метаданные `Dropls` на Windows.
