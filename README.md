<div align="center">

# Dropls

**Fast, private local Wi‑Fi file & folder transfer between Android, macOS, Windows, Linux, and Web**
No cloud · No compression · No accounts · TLS + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app)
[![Latest Release](https://img.shields.io/badge/Release-v0.9.60-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_GPUI-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)

**[English](#-english)** · **[Русский](docs/README.ru.md)** · **[Беларуская](docs/README.be.md)** · **[Українська](docs/README.uk.md)** · **[Deutsch](docs/README.de-DE.md)** · **[Español](docs/README.es-419.md)** · **[Português](docs/README.pt-BR.md)** · **[Bahasa Indonesia](docs/README.id.md)** · **[한국어](docs/README.ko-KR.md)** · **[简体中文](docs/README.zh-CN.md)** · **[繁體中文](docs/README.zh-TW.md)**

</div>

---

## 🇬🇧 English

### Latest Release — `v0.9.60`

All desktop versions (**macOS, Windows, Linux**) run on the unified native **Rust core (`dropls-core`) + GPUI** (Metal / DirectX / Vulkan — instant launch, 60 FPS, no WebView).

| Platform | Version | Download / Store |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.60` | [Dropls-Mac-0.9.60-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Mac-0.9.60-arm64.dmg) (`12 MB`) |
| **Windows** (Windows 10/11 x64) | `0.9.55` | [Dropls-Windows-0.9.55-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Windows-0.9.55-x64-Setup.exe) (`8.1 MB`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.53` | [Dropls_0.9.53_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls_0.9.53_amd64.deb) (`13 MB`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.52` | [Dropls-Android-0.9.52.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/android-v0.9.52/Dropls-Android-0.9.52.apk) (`23 MB`) · [Release `android-v0.9.52` ↗](https://github.com/Beloshapkins/dropls-releases/releases/tag/android-v0.9.52) (Obtainium / APKUpdater) |
| **Checksums** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/SHA256SUMS.txt) |

#### What's new in `v0.9.60`
- **Full localization into 11 languages:** Belarusian (`be`), German (`de-DE`), English (`en`), Spanish (`es-419`), Indonesian (`id`), Korean (`ko-KR`), Portuguese (`pt-BR`), Russian (`ru`), Ukrainian (`uk`), Simplified Chinese (`zh-CN`), and Traditional Chinese (`zh-TW`).
- **Automatic OS language detection** on first launch across macOS, Windows, Linux, and Android.
- **Quick home screen toggle:** switches between your system language and English (`CN` / `TW` badges for Chinese; opens the Language menu when the OS is already English and no second language is set).
- **Dedicated Language menu in Settings** with `System (<language>)` and all 11 native endonyms — instant switching without restarting.
- **Localized What's New dialog**, tray menu, notifications, history, diagnostics, camera uploads, and corporate network screens.

---

## 🇷🇺 Русский

### Актуальный релиз — `v0.9.60`

Все десктопные версии (**macOS, Windows и Linux**) работают на едином нативном ядре **`dropls-core` на Rust + GPUI** (Metal / DirectX / Vulkan — мгновенный запуск, 60 FPS, без WebView).

| Платформа | Версия | Установщик / Магазин |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.60` | [Dropls-Mac-0.9.60-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Mac-0.9.60-arm64.dmg) (`12 МБ`) |
| **Windows** (Windows 10/11 x64) | `0.9.55` | [Dropls-Windows-0.9.55-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Windows-0.9.55-x64-Setup.exe) (`8.1 МБ`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.53` | [Dropls_0.9.53_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls_0.9.53_amd64.deb) (`13 МБ`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.52` | [Dropls-Android-0.9.52.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/android-v0.9.52/Dropls-Android-0.9.52.apk) (`23 МБ`) · [Релиз `android-v0.9.52` ↗](https://github.com/Beloshapkins/dropls-releases/releases/tag/android-v0.9.52) (Obtainium / APKUpdater) |
| **Контрольные суммы** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/SHA256SUMS.txt) |

#### Что нового в `v0.9.60`
- **Полная локализация на 11 языков:** белорусский (`be`), немецкий (`de-DE`), английский (`en`), испанский (`es-419`), индонезийский (`id`), корейский (`ko-KR`), португальский (`pt-BR`), русский (`ru`), украинский (`uk`), упрощённый китайский (`zh-CN`) и традиционный китайский (`zh-TW`).
- **Автоматическое определение языка системы** при первом запуске на macOS, Windows, Linux и Android.
- **Быстрый переключатель на главном экране:** всегда переключает между системным языком и английским (бейджи `CN` / `TW` для китайского; если система на английском и второй язык не выбран — открывает меню языка в настройках).
- **Отдельное меню выбора языка в настройках** с пунктом `Системный (<язык>)` и всеми 11 языками на родном языке — мгновенное переключение без перезапуска.
- **Полный перевод окна «Что нового»**, меню трея, уведомлений, истории, диагностики, автозагрузки и корпоративной сети.
