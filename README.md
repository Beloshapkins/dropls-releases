# Dropls — Releases

Прямая передача файлов и папок по локальному Wi‑Fi между **Android, macOS, Windows, Linux и Web (Dropls Lite)** без облаков, сжатия и регистрации.

Сайт проекта: **[dropls.app](https://dropls.app)** · Веб-версия без установки: **[lite.dropls.app](https://lite.dropls.app/?mode=browser)** · Подробнее о Lite: **[dropls.app/ru/lite/](https://dropls.app/ru/lite/)**

## Актуальный релиз — Отправка из буфера обмена в 1 клик (`dropls-2026-12-clipboard`)

| Платформа | Версия | Установщик |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.36` | [Dropls-Mac-0.9.36-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-clipboard/Dropls-Mac-0.9.36-arm64.dmg) |
| **Windows** (Windows 10/11 x64) | `0.9.34` | [Dropls-Windows-0.9.34-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-clipboard/Dropls-Windows-0.9.34-x64-Setup.exe) |
| **Android** (Android 10+ / Android TV) | `0.9.31` | [Dropls-Android-0.9.31.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-clipboard/Dropls-Android-0.9.31.apk) |
| **Linux** (Ubuntu / Debian x64) | `0.9.27` | [Dropls-Linux-0.9.27-amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-clipboard/Dropls-Linux-0.9.27-amd64.deb) |
| **Контрольные суммы** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-clipboard/SHA256SUMS.txt) |

### Что нового
- **Отправка из буфера обмена в 1 клик (все платформы):** скопируйте файл, несколько фото, папку или текст (`⌘C` / `Ctrl+C` / «Копировать» на Android) → откройте Dropls → нажмите на пузырёк устройства.
- **Мгновенная мультиотправка:** буфер остаётся активным, поэтому можно кликнуть подряд по нескольким устройствам и разослать файл сразу всем.
- **Живая индикация и полный контроль:** маленькие пузырьки по краям окна, кнопка **«× Сбросить буфер»** и переключатель включения/выключения в настройках.
- **Android 0.9.31:** поддержка сразу нескольких скопированных фото/файлов из галереи.
- **Работа без интернета и через раздачу с телефона:** обнаружение по локальной сети (UDP 59316) работает полностью автономно.
