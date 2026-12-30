<div align="center">

# Dropls

**Хуткая і прыватная перадача файлаў і папак па Wi‑Fi паміж Android, macOS, Windows, Linux і Web**
Без воблака · Без сціску · Без акаўнтаў · TLS + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app)
[![Latest Release](https://img.shields.io/badge/Release-v0.9.60-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_GPUI-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)

[English](../README.md) · [Русский](README.ru.md) · **Беларуская** · [Українська](README.uk.md) · [Deutsch](README.de-DE.md) · [Español](README.es-419.md) · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [한국어](README.ko-KR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

</div>

---

### Актуальны рэліз — `v0.9.60`

Усе дэсктопныя версіі (**macOS, Windows і Linux**) працуюць на адзіным натыўным ядры **`dropls-core` на Rust + GPUI** (Metal / DirectX / Vulkan — імгненны запуск, 60 FPS, без WebView).

| Платформа | Версія | Усталёўнік / Крама |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.60` | [Dropls-Mac-0.9.60-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Mac-0.9.60-arm64.dmg) (`12 МБ`) |
| **Windows** (Windows 10/11 x64) | `0.9.55` | [Dropls-Windows-0.9.55-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Windows-0.9.55-x64-Setup.exe) (`8.1 МБ`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.53` | [Dropls_0.9.53_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls_0.9.53_amd64.deb) (`13 МБ`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.52` | [Dropls-Android-0.9.52.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/android-v0.9.52/Dropls-Android-0.9.52.apk) (`23 МБ`) · [Рэліз `android-v0.9.52` ↗](https://github.com/Beloshapkins/dropls-releases/releases/tag/android-v0.9.52) (Obtainium / APKUpdater) |
| **Кантрольныя сумы** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/SHA256SUMS.txt) |

#### Што новага ў `v0.9.60`
- **Поўная лакалізацыя на 11 моў:** беларуская (`be`), нямецкая (`de-DE`), англійская (`en`), іспанская (`es-419`), інданезійская (`id`), карэйская (`ko-KR`), партугальская (`pt-BR`), руская (`ru`), украінская (`uk`), спрошчаная кітайская (`zh-CN`) і традыцыйная кітайская (`zh-TW`).
- **Аўтаматычнае вызначэнне мовы сістэмы** пры першым запуску на macOS, Windows, Linux і Android.
- **Хуткі пераключальнік на галоўным экране:** пераключае паміж сістэмнай мовай і англійскай (бэйджы `CN` / `TW` для кітайскай).
- **Асобнае меню выбару мовы ў наладах** з пунктам `Сістэмная (<мова>)` і ўсімі 11 мовамі — імгненнае пераключэнне без перазапуску.
- **Поўны пераклад акна «Што новага»**, меню трэя, апавяшчэнняў, гісторыі, дыягностыкі, аўтазагрузкі і карпаратыўнай сеткі.
