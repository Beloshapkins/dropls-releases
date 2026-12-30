<div align="center">

# Dropls

**在 Android、macOS、Windows、Linux 与网页之间通过本地 Wi‑Fi 快速私密传输文件与文件夹**
无云端 · 无压缩 · 无需账号 · TLS + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app)
[![Latest Release](https://img.shields.io/badge/Release-v0.9.60-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_GPUI-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · [Українська](README.uk.md) · [Deutsch](README.de-DE.md) · [Español](README.es-419.md) · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [한국어](README.ko-KR.md) · **简体中文** · [繁體中文](README.zh-TW.md)

</div>

---

### 最新版本 — `v0.9.60`

所有桌面版本（**macOS、Windows、Linux**）均基于统一的原生 **Rust 核心（`dropls-core`）+ GPUI**（Metal / DirectX / Vulkan — 秒开、60 FPS、无 WebView）。

| 平台 | 版本 | 下载 / 商店 |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.60` | [Dropls-Mac-0.9.60-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Mac-0.9.60-arm64.dmg) (`12 MB`) |
| **Windows** (Windows 10/11 x64) | `0.9.55` | [Dropls-Windows-0.9.55-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Windows-0.9.55-x64-Setup.exe) (`8.1 MB`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.53` | [Dropls_0.9.53_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls_0.9.53_amd64.deb) (`13 MB`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.52` | [Dropls-Android-0.9.52.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/android-v0.9.52/Dropls-Android-0.9.52.apk) (`23 MB`) · [发行版 `android-v0.9.52` ↗](https://github.com/Beloshapkins/dropls-releases/releases/tag/android-v0.9.52) (Obtainium / APKUpdater) |
| **校验和** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/SHA256SUMS.txt) |

#### `v0.9.60` 更新内容
- **全面本地化至 11 种语言：**白俄罗斯语（`be`）、德语（`de-DE`）、英语（`en`）、西班牙语（`es-419`）、印尼语（`id`）、韩语（`ko-KR`）、葡萄牙语（`pt-BR`）、俄语（`ru`）、乌克兰语（`uk`）、简体中文（`zh-CN`）、繁体中文（`zh-TW`）。
- **首次启动自动识别系统语言**（支持 macOS、Windows、Linux 与 Android）。
- **主界面快捷切换按钮：**在系统语言与英语之间切换（中文显示 `CN` / `TW`）。
- **设置内独立语言菜单：**提供 `系统 (<语言>)` 及全部 11 种原生语言名称，无需重启即时切换。
- **更新内容弹窗**、托盘菜单、通知、历史记录、网络诊断、相机自动上传与企业网络界面全面翻译。
