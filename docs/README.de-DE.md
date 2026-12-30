<div align="center">

# Dropls

**Schnelle, private Datei- und Ordnerübertragung per WLAN zwischen Android, macOS, Windows, Linux und Web**
Ohne Cloud · Ohne Komprimierung · Ohne Konten · TLS + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app)
[![Latest Release](https://img.shields.io/badge/Release-v0.9.60-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_GPUI-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · [Українська](README.uk.md) · **Deutsch** · [Español](README.es-419.md) · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [한국어](README.ko-KR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

</div>

---

### Aktuelle Version — `v0.9.60`

Alle Desktop-Versionen (**macOS, Windows, Linux**) nutzen den gemeinsamen nativen **Rust-Kern (`dropls-core`) + GPUI** (Metal / DirectX / Vulkan — schneller Start, 60 FPS, ohne WebView).

| Plattform | Version | Download / Store |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.60` | [Dropls-Mac-0.9.60-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Mac-0.9.60-arm64.dmg) (`12 MB`) |
| **Windows** (Windows 10/11 x64) | `0.9.55` | [Dropls-Windows-0.9.55-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Windows-0.9.55-x64-Setup.exe) (`8.1 MB`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.53` | [Dropls_0.9.53_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls_0.9.53_amd64.deb) (`13 MB`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.52` | [Dropls-Android-0.9.52.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/android-v0.9.52/Dropls-Android-0.9.52.apk) (`23 MB`) · [Release `android-v0.9.52` ↗](https://github.com/Beloshapkins/dropls-releases/releases/tag/android-v0.9.52) (Obtainium / APKUpdater) |
| **Prüfsummen** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/SHA256SUMS.txt) |

#### Was ist neu in `v0.9.60`
- **Vollständige Lokalisierung in 11 Sprachen:** Belarussisch (`be`), Deutsch (`de-DE`), Englisch (`en`), Spanisch (`es-419`), Indonesisch (`id`), Koreanisch (`ko-KR`), Portugiesisch (`pt-BR`), Russisch (`ru`), Ukrainisch (`uk`), vereinfachtes Chinesisch (`zh-CN`) und traditionelles Chinesisch (`zh-TW`).
- **Automatische Erkennung der Systemsprache** beim ersten Start auf macOS, Windows, Linux und Android.
- **Schneller Umschalter auf dem Startbildschirm:** wechselt zwischen Systemsprache und Englisch (`CN` / `TW` für Chinesisch).
- **Eigenes Sprachmenü in den Einstellungen** mit `System (<Sprache>)` und allen 11 Sprachen — sofortiges Umschalten ohne Neustart.
- **Übersetztes „Was ist neu“-Fenster**, Tray-Menü, Benachrichtigungen, Verlauf, Diagnose, Kamera-Uploads und Firmennetzwerk.
