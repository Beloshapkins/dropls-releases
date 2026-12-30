<div align="center">

# Dropls

**Швидка та приватна передача файлів і папок по Wi‑Fi між Android, macOS, Windows, Linux і Web**
Без хмари · Без стиснення · Без акаунтів · TLS + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app)
[![Latest Release](https://img.shields.io/badge/Release-v0.9.60-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_GPUI-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · **Українська** · [Deutsch](README.de-DE.md) · [Español](README.es-419.md) · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [한국어](README.ko-KR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

</div>

---

### Актуальний реліз — `v0.9.60`

Усі десктопні версії (**macOS, Windows і Linux**) працюють на єдиному нативному ядрі **`dropls-core` на Rust + GPUI** (Metal / DirectX / Vulkan — миттєвий запуск, 60 FPS, без WebView).

| Платформа | Версія | Інсталятор / Магазин |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.60` | [Dropls-Mac-0.9.60-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Mac-0.9.60-arm64.dmg) (`12 МБ`) |
| **Windows** (Windows 10/11 x64) | `0.9.55` | [Dropls-Windows-0.9.55-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Windows-0.9.55-x64-Setup.exe) (`8.1 МБ`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.53` | [Dropls_0.9.53_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls_0.9.53_amd64.deb) (`13 МБ`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.52` | [Dropls-Android-0.9.52.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/android-v0.9.52/Dropls-Android-0.9.52.apk) (`23 МБ`) · [Реліз `android-v0.9.52` ↗](https://github.com/Beloshapkins/dropls-releases/releases/tag/android-v0.9.52) (Obtainium / APKUpdater) |
| **Контрольні суми** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/SHA256SUMS.txt) |

#### Що нового в `v0.9.60`
- **Повна локалізація 11 мовами:** білоруська (`be`), німецька (`de-DE`), англійська (`en`), іспанська (`es-419`), індонезійська (`id`), корейська (`ko-KR`), португальська (`pt-BR`), російська (`ru`), українська (`uk`), спрощена китайська (`zh-CN`) і традиційна китайська (`zh-TW`).
- **Автоматичне визначення мови системи** під час першого запуску на macOS, Windows, Linux і Android.
- **Швидкий перемикач на головному екрані:** перемикає між системною мовою та англійською (бейджі `CN` / `TW` для китайської).
- **Окреме меню вибору мови в налаштуваннях** з пунктом `Системна (<мова>)` та всіма 11 мовами — миттєве перемикання без перезапуску.
- **Повний переклад вікна «Що нового»**, меню трею, сповіщень, історії, діагностики, автозавантаження та корпоративної мережі.
