<div align="center">

# Dropls

**在 Android、macOS、Windows、Linux 與網頁之間透過區域 Wi‑Fi 快速私密傳輸檔案與資料夾**
無雲端 · 無壓縮 · 無需帳號 · TLS + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app)
[![Latest Release](https://img.shields.io/badge/Release-v0.9.60-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_GPUI-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · [Українська](README.uk.md) · [Deutsch](README.de-DE.md) · [Español](README.es-419.md) · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [한국어](README.ko-KR.md) · [简体中文](README.zh-CN.md) · **繁體中文**

</div>

---

### 最新版本 — `v0.9.60`

所有桌面版本（**macOS、Windows、Linux**）皆採用統一的原生 **Rust 核心（`dropls-core`）+ GPUI**（Metal / DirectX / Vulkan — 即刻啟動、60 FPS、無 WebView）。

| 平台 | 版本 | 下載 / 商店 |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.60` | [Dropls-Mac-0.9.60-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Mac-0.9.60-arm64.dmg) (`12 MB`) |
| **Windows** (Windows 10/11 x64) | `0.9.55` | [Dropls-Windows-0.9.55-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Windows-0.9.55-x64-Setup.exe) (`8.1 MB`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.53` | [Dropls_0.9.53_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls_0.9.53_amd64.deb) (`13 MB`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.52` | [Dropls-Android-0.9.52.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/android-v0.9.52/Dropls-Android-0.9.52.apk) (`23 MB`) · [發行版 `android-v0.9.52` ↗](https://github.com/Beloshapkins/dropls-releases/releases/tag/android-v0.9.52) (Obtainium / APKUpdater) |
| **驗證碼** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/SHA256SUMS.txt) |

#### `v0.9.60` 新功能
- **完整在地化至 11 種語言：**白俄羅斯語（`be`）、德語（`de-DE`）、英語（`en`）、西班牙語（`es-419`）、印尼語（`id`）、韓語（`ko-KR`）、葡萄牙語（`pt-BR`）、俄語（`ru`）、烏克蘭語（`uk`）、簡體中文（`zh-CN`）、繁體中文（`zh-TW`）。
- **首次啟動自動偵測系統語言**（支援 macOS、Windows、Linux 與 Android）。
- **主畫面快速切換按鈕：**在系統語言與英文之間切換（中文顯示 `CN` / `TW`）。
- **設定內獨立語言選單：**提供 `系統 (<語言>)` 與全部 11 種原生語言名稱，無需重新啟動即可即時切換。
- **新功能視窗**、系統匣選單、通知、歷史紀錄、網路診斷、相機自動上傳與企業網路介面全面在地化。
