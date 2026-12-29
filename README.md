<div align="center">

# Dropls

**Fast, private local Wi‑Fi file & folder transfer between Android, macOS, Windows, Linux, and Web**
No cloud · No compression · No accounts · TLS + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app)
[![Latest Release](https://img.shields.io/badge/Release-v0.9.59-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.59)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_GPUI-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.59)

**[English](#-english)** · **[Русский](#-русский)**

</div>

---

## 🇬🇧 English

### Latest Release — `v0.9.59`

All desktop versions (**macOS, Windows, Linux**) run on the unified native **Rust core (`dropls-core`) + GPUI** (Metal / DirectX / Vulkan — instant launch, 60 FPS, no WebView).

| Platform | Version | Download / Store |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.59` | [Dropls-Mac-0.9.59-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.59/Dropls-Mac-0.9.59-arm64.dmg) (`12 MB`) |
| **Windows** (Windows 10/11 x64) | `0.9.54` | [Dropls-Windows-0.9.54-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.59/Dropls-Windows-0.9.54-x64-Setup.exe) (`8.0 MB`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.52` | [Dropls_0.9.52_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.59/Dropls_0.9.52_amd64.deb) (`13 MB`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.51` | [Dropls-Android-0.9.51.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/android-v0.9.51/Dropls-Android-0.9.51.apk) (`23 MB`) · [Release `android-v0.9.51` ↗](https://github.com/Beloshapkins/dropls-releases/releases/tag/android-v0.9.51) (Obtainium / APKUpdater) |
| **Checksums** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.59/SHA256SUMS.txt) |

#### What's new in `v0.9.59`
- **New OS-specific Dropls brand logos:** tailored icons for macOS, Windows, Linux, **Microsoft Store** (`0.9.54.0`), and **Snap Store** (`0.9.52`, rev 20), plus a full-color brand icon in the header of all desktop apps.
- **Monochrome transparent tray icon (macOS / Linux):** native template icon on macOS adapting to light/dark menu bars, and crisp white monochrome on Linux matching Android's notification shade icon. Windows keeps its standard full-color tray icon.
- **macOS (`0.9.59`):** reduced memory usage when minimized or hidden (stops idle rendering and releases unused memory back to the OS).
- **Android (`0.9.51`):** full `Adaptive Icon` with **Material You** monochrome themed icon support on Android 13+, plus updated notification shade and Quick Settings tile icon.
- Includes all recent fixes: 60 FPS desktop performance, full incoming receive animation, auto-backup reliability, Share window activation, History swipe-to-dismiss, and full RU/EN localization.

---

## 🇷🇺 Русский

### Актуальный релиз — `v0.9.59`

Все десктопные версии (**macOS, Windows и Linux**) работают на едином нативном ядре **`dropls-core` на Rust + GPUI** (Metal / DirectX / Vulkan — мгновенный запуск, 60 FPS, без WebView).

| Платформа | Версия | Установщик / Магазин |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.59` | [Dropls-Mac-0.9.59-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.59/Dropls-Mac-0.9.59-arm64.dmg) (`12 МБ`) |
| **Windows** (Windows 10/11 x64) | `0.9.54` | [Dropls-Windows-0.9.54-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.59/Dropls-Windows-0.9.54-x64-Setup.exe) (`8.0 МБ`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.52` | [Dropls_0.9.52_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.59/Dropls_0.9.52_amd64.deb) (`13 МБ`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.51` | [Dropls-Android-0.9.51.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/android-v0.9.51/Dropls-Android-0.9.51.apk) (`23 МБ`) · [Релиз `android-v0.9.51` ↗](https://github.com/Beloshapkins/dropls-releases/releases/tag/android-v0.9.51) (Obtainium / APKUpdater) |
| **Контрольные суммы** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.59/SHA256SUMS.txt) |

#### Что нового в `v0.9.59`
- **Новые фирменные логотипы Dropls под каждую ОС:** отдельные значки для macOS, Windows и Linux, обновлённые иконки и плитки в **Microsoft Store** (`0.9.54.0`) и **Snap Store** (`0.9.52`, rev 20), а также цветной логотип в шапке всех десктопных приложений.
- **Монохромная прозрачная иконка в трее (macOS / Linux):** нативный `template`-значок на macOS под светлую и тёмную строку меню и белая монохромная иконка на Linux (как в шторке Android). На Windows оставлена стандартная цветная иконка.
- **macOS (`0.9.59`):** сниженное потребление памяти в свёрнутом виде (остановка холостой отрисовки и возврат неиспользуемой памяти системе).
- **Android (`0.9.51`):** полноценная адаптивная иконка (`Adaptive Icon`) с поддержкой монохромной темы **Material You** на Android 13+, обновлённый значок для шторки уведомлений и плитки быстрых настроек.
- Сохранены все последние улучшения: 60 FPS на десктопах, анимация приёма, надёжность автобэкапа, активация окна при «Поделиться», плавный свайп шторки «Истории» и полная локализация RU/EN.
