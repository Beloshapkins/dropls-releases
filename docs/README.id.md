<div align="center">

# Dropls

**Transfer file dan folder lokal via Wi‑Fi yang cepat dan privat antara Android, macOS, Windows, Linux, dan Web**
Tanpa cloud · Tanpa kompresi · Tanpa akun · TLS + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app)
[![Latest Release](https://img.shields.io/badge/Release-v0.9.60-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_GPUI-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · [Українська](README.uk.md) · [Deutsch](README.de-DE.md) · [Español](README.es-419.md) · [Português](README.pt-BR.md) · **Bahasa Indonesia** · [한국어](README.ko-KR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

</div>

---

### Rilis terbaru — `v0.9.60`

Semua versi desktop (**macOS, Windows, Linux**) berjalan di inti native **Rust (`dropls-core`) + GPUI** (Metal / DirectX / Vulkan — buka instan, 60 FPS, tanpa WebView).

| Platform | Versi | Unduh / Toko |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.60` | [Dropls-Mac-0.9.60-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Mac-0.9.60-arm64.dmg) (`12 MB`) |
| **Windows** (Windows 10/11 x64) | `0.9.55` | [Dropls-Windows-0.9.55-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Windows-0.9.55-x64-Setup.exe) (`8.1 MB`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.53` | [Dropls_0.9.53_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls_0.9.53_amd64.deb) (`13 MB`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.52` | [Dropls-Android-0.9.52.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/android-v0.9.52/Dropls-Android-0.9.52.apk) (`23 MB`) · [Rilis `android-v0.9.52` ↗](https://github.com/Beloshapkins/dropls-releases/releases/tag/android-v0.9.52) (Obtainium / APKUpdater) |
| **Checksum** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/SHA256SUMS.txt) |

#### Yang baru di `v0.9.60`
- **Lokalisasi penuh ke 11 bahasa:** Belarus (`be`), Jerman (`de-DE`), Inggris (`en`), Spanyol (`es-419`), Indonesia (`id`), Korea (`ko-KR`), Portugis (`pt-BR`), Rusia (`ru`), Ukraina (`uk`), Mandarin Sederhana (`zh-CN`), dan Mandarin Tradisional (`zh-TW`).
- **Deteksi bahasa sistem otomatis** saat pertama kali dibuka di macOS, Windows, Linux, dan Android.
- **Tombol cepat di layar utama:** beralih antara bahasa sistem dan bahasa Inggris (label `CN` / `TW` untuk Mandarin).
- **Menu Bahasa khusus di Pengaturan** dengan `Sistem (<bahasa>)` dan semua 11 bahasa asli — berganti seketika tanpa memulai ulang.
- **Dialog Yang Baru**, menu baki, notifikasi, riwayat, diagnostik, unggahan kamera, dan jaringan perusahaan kini diterjemahkan penuh.
