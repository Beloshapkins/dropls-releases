<div align="center">

# Dropls

**Transferencia rápida y privada de archivos y carpetas por Wi‑Fi entre Android, macOS, Windows, Linux y Web**
Sin nube · Sin compresión · Sin cuentas · TLS + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app)
[![Latest Release](https://img.shields.io/badge/Release-v0.9.60-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_GPUI-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · [Українська](README.uk.md) · [Deutsch](README.de-DE.md) · **Español** · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [한국어](README.ko-KR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

</div>

---

### Última versión — `v0.9.60`

Todas las versiones de escritorio (**macOS, Windows, Linux**) usan el núcleo nativo unificado en **Rust (`dropls-core`) + GPUI** (Metal / DirectX / Vulkan — inicio instantáneo, 60 FPS, sin WebView).

| Plataforma | Versión | Descarga / Tienda |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.60` | [Dropls-Mac-0.9.60-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Mac-0.9.60-arm64.dmg) (`12 MB`) |
| **Windows** (Windows 10/11 x64) | `0.9.55` | [Dropls-Windows-0.9.55-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Windows-0.9.55-x64-Setup.exe) (`8.1 MB`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.53` | [Dropls_0.9.53_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls_0.9.53_amd64.deb) (`13 MB`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.52` | [Dropls-Android-0.9.52.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/android-v0.9.52/Dropls-Android-0.9.52.apk) (`23 MB`) · [Versión `android-v0.9.52` ↗](https://github.com/Beloshapkins/dropls-releases/releases/tag/android-v0.9.52) (Obtainium / APKUpdater) |
| **Sumas de verificación** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/SHA256SUMS.txt) |

#### Novedades en `v0.9.60`
- **Localización completa en 11 idiomas:** bielorruso (`be`), alemán (`de-DE`), inglés (`en`), español (`es-419`), indonesio (`id`), coreano (`ko-KR`), portugués (`pt-BR`), ruso (`ru`), ucraniano (`uk`), chino simplificado (`zh-CN`) y chino tradicional (`zh-TW`).
- **Detección automática del idioma del sistema** en el primer inicio en macOS, Windows, Linux y Android.
- **Botón rápido en la pantalla principal:** alterna entre el idioma del sistema y el inglés (`CN` / `TW` para chino).
- **Menú dedicado de Idioma en Configuración** con `Sistema (<idioma>)` y los 11 idiomas nativos — cambio instantáneo sin reiniciar.
- **Ventana de novedades traducida**, menú de bandeja, notificaciones, historial, diagnóstico, subidas de cámara y red corporativa.
