<div align="center">

# Dropls

**Fast, private local Wi‑Fi file & folder transfer between Android, macOS, Windows, Linux, and Web**
No cloud · No compression · No accounts · TLS + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app)
[![Dropls Lite](https://img.shields.io/badge/Web_Lite-lite.dropls.app-2AABEE?style=flat-square)](https://lite.dropls.app/?mode=browser)
[![Latest Release](https://img.shields.io/badge/Release-dropls--2026--12--rust-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/dropls-2026-12-rust)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_Tauri_v2-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/dropls-2026-12-rust)

**[English](#-english)** · **[Русский](#-русский)**

</div>

---

## 🇬🇧 English

### Latest Release — Full Desktop Migration to Rust + Tauri v2 (`dropls-2026-12-rust`)

All desktop versions of Dropls (**macOS, Windows, and Linux**) now run on a single native **Rust core (`dropls-core`)** with **Tauri v2** — making the app dramatically **faster, lighter, and more stable**.

| Platform | Version | Download / Store |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.47` | [Dropls-Mac-0.9.47-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/Dropls-Mac-0.9.47-arm64.dmg) (`7.4 MB`) |
| **Windows** (Windows 10/11 x64) | `0.9.41` | [Dropls-Windows-0.9.42-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/Dropls-Windows-0.9.42-x64-Setup.exe) (`4.4 MB`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.42` | [Dropls-Linux-0.9.42-amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/Dropls-Linux-0.9.42-amd64.deb) (`8.1 MB`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.35` | [Dropls-Android-0.9.35.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/Dropls-Android-0.9.35.apk) |
| **Checksums** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/SHA256SUMS.txt) |

#### Why we moved to Rust — and what it delivers
- **Dramatically lower RAM & battery usage:** background memory dropped from **~370 MB** down to **~12–69 MB**, and idle CPU usage dropped to **1–3%** with zero background spikes.
- **Tiny installers & instant startup:** lightweight native binaries (`4.4 MB` Windows Setup, `7.4 MB` macOS DMG, `8.1 MB` Linux DEB) instead of heavy Electron bundles.
- **One unified, rock-solid core (`dropls-core`):** identical protocol, TLS + SHA‑256 verification, device discovery, clipboard sending, and corporate network support across macOS, Windows, and Linux.

#### What's new in this update
- **Large-file preparation animation (all platforms):** while hashing large videos before transfer, small bubbles burst around the center bubble with a clear **“Preparing file…”** status so you always know the app is working.
- **Full EN/RU system tray localization:** tray menu actions (`Open Dropls`, `Hide / Resume discovery`, `Quit Dropls`) automatically follow your selected interface language on all desktops.
- **UI & Store polish:** sleek circular dialog close button, cleaner Appearance card, fixed Linux dock icon, and fresh builds on **Microsoft Store** and **Snap Store**.

---

## 🇷🇺 Русский

### Актуальный релиз — Полный переход десктопов на Rust + Tauri v2 (`dropls-2026-12-rust`)

Все десктопные версии Dropls (**macOS, Windows и Linux**) теперь работают на едином нативном ядре **`dropls-core` на Rust** и лёгкой оболочке **Tauri v2**. Приложение стало заметно **быстрее, легче и стабильнее**.

| Платформа | Версия | Установщик / Магазин |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.47` | [Dropls-Mac-0.9.47-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/Dropls-Mac-0.9.47-arm64.dmg) (`7.4 МБ`) |
| **Windows** (Windows 10/11 x64) | `0.9.41` | [Dropls-Windows-0.9.42-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/Dropls-Windows-0.9.42-x64-Setup.exe) (`4.4 МБ`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.42` | [Dropls-Linux-0.9.42-amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/Dropls-Linux-0.9.42-amd64.deb) (`8.1 МБ`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.35` | [Dropls-Android-0.9.35.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/Dropls-Android-0.9.35.apk) |
| **Контрольные суммы** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/SHA256SUMS.txt) |

#### Почему мы перешли на Rust и что это дало
- **В разы меньше памяти и расхода батареи:** потребление ОЗУ в фоне снизилось с **~370 МБ** до **~12–69 МБ**, а нагрузка на процессор в фоне — до **1–3%** без постоянных скачков.
- **Компактные установщики и мгновенный запуск:** вместо тяжёлого Electron — лёгкий нативный бинарник (`4.4 МБ` на Windows, `7.4 МБ` на macOS, `8.1 МБ` на Linux).
- **Единое быстрое и стабильное ядро (`dropls-core`):** одинаковый протокол, TLS + SHA‑256, обнаружение устройств, буфер обмена и корпоративная сеть на macOS, Windows и Linux.

#### Что нового в этом обновлении
- **Анимация подготовки больших файлов (все платформы):** пока перед отправкой считается контрольная сумма большого видео, вокруг центрального пузырька вылетают и лопаются мелкие пузырьки со статусом **«Подготовка файла…»**.
- **Полная локализация трея (RU/EN):** пункты меню трея автоматически переключаются вслед за языком интерфейса на всех десктопах.
- **Полировка интерфейса и сторов:** аккуратная круглая кнопка закрытия в диалогах, гармоничная карточка «Оформление», исправленная иконка в доке Linux, свежие сборки в **Microsoft Store** и **Snap Store**.
