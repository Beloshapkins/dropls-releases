<div align="center">

# Dropls

**Android, macOS, Windows, Linux 및 웹 간 빠르고 안전한 로컬 Wi‑Fi 파일·폴더 전송**
클라우드 없음 · 압축 없음 · 계정 불필요 · TLS + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app)
[![Latest Release](https://img.shields.io/badge/Release-v0.9.60-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_GPUI-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-releases/releases/tag/v0.9.60)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · [Українська](README.uk.md) · [Deutsch](README.de-DE.md) · [Español](README.es-419.md) · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · **한국어** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

</div>

---

### 최신 릴리스 — `v0.9.60`

모든 데스크톱 버전(**macOS, Windows, Linux**)은 통합 네이티브 **Rust 코어(`dropls-core`) + GPUI** 기반으로 동작합니다 (Metal / DirectX / Vulkan — 즉시 실행, 60 FPS, WebView 미사용).

| 플랫폼 | 버전 | 다운로드 / 스토어 |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.60` | [Dropls-Mac-0.9.60-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Mac-0.9.60-arm64.dmg) (`12 MB`) |
| **Windows** (Windows 10/11 x64) | `0.9.55` | [Dropls-Windows-0.9.55-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls-Windows-0.9.55-x64-Setup.exe) (`8.1 MB`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.53` | [Dropls_0.9.53_amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/Dropls_0.9.53_amd64.deb) (`13 MB`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.52` | [Dropls-Android-0.9.52.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/android-v0.9.52/Dropls-Android-0.9.52.apk) (`23 MB`) · [릴리스 `android-v0.9.52` ↗](https://github.com/Beloshapkins/dropls-releases/releases/tag/android-v0.9.52) (Obtainium / APKUpdater) |
| **체크섬** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/v0.9.60/SHA256SUMS.txt) |

#### `v0.9.60`의 새로운 기능
- **11개 언어 완벽 지원:** 벨라루스어(`be`), 독일어(`de-DE`), 영어(`en`), 스페인어(`es-419`), 인도네시아어(`id`), 한국어(`ko-KR`), 포르투갈어(`pt-BR`), 러시아어(`ru`), 우크라이나어(`uk`), 중국어 간체(`zh-CN`), 중국어 번체(`zh-TW`).
- **첫 실행 시 시스템 언어 자동 감지** (macOS, Windows, Linux, Android 지원).
- **홈 화면 빠른 전환 버튼:** 시스템 언어와 영어를 빠르게 전환합니다(중국어는 `CN` / `TW` 표시).
- **설정 내 전용 언어 메뉴:** `시스템 (<언어>)` 및 11개 언어 원어명 지원 — 재시작 없이 즉시 반영됩니다.
- **새로운 기능 안내**, 트레이 메뉴, 알림, 기록, 진단, 카메라 자동 업로드, 회사 네트워크 화면까지 모두 현지화되었습니다.
