# Dropls — Releases

Прямая передача файлов и папок по локальному Wi‑Fi между **Android, macOS, Windows, Linux и Web (Dropls Lite)** без облаков, сжатия и регистрации.

Сайт проекта: **[dropls.app](https://dropls.app)** · Веб-версия без установки: **[lite.dropls.app](https://lite.dropls.app/?mode=browser)** · Подробнее о Lite: **[dropls.app/ru/lite/](https://dropls.app/ru/lite/)**

## Актуальный релиз — Стабильные пузырьки, единый буфер обмена и меню трея (`dropls-2026-12-polish`)

| Платформа | Версия | Установщик |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.40` | [Dropls-Mac-0.9.40-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-polish/Dropls-Mac-0.9.40-arm64.dmg) |
| **Windows** (Windows 10/11 x64) | `0.9.37` | [Dropls-Windows-0.9.37-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-polish/Dropls-Windows-0.9.37-x64-Setup.exe) |
| **Android** (Android 10+ / Android TV) | `0.9.34` | [Dropls-Android-0.9.34.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-polish/Dropls-Android-0.9.34.apk) |
| **Linux** (Ubuntu / Debian x64) | `0.9.37` | [Dropls-Linux-0.9.37-amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-polish/Dropls-Linux-0.9.37-amd64.deb) |
| **Контрольные суммы** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-polish/SHA256SUMS.txt) |

### Что нового
- **Стабильные пузырьки без дублей (все платформы):** устранено временное дублирование одного и того же устройства при переключении между mDNS и локальным обнаружением.
- **Единая кнопка «Сбросить буфер» и её позиция:** кнопка приведена к единому капсульному стилю как на macOS на всех платформах; в **Настройки → Буфер обмена** добавлен выбор расположения (**Слева / По центру / Справа**).
- **Быстрое скрытие из трея (macOS, Windows, Linux):** в меню иконки в трее добавлен пункт **«Скрыть обнаружение / Возобновить обнаружение»**.
- **Папка приёма по умолчанию `Dropls`:** на всех платформах файлы по умолчанию сохраняются в `Downloads/Dropls` (`Загрузки/Dropls`).
- **macOS `0.9.40`:** полный переход на `Dropls` (`app.dropls.macos`, `DroplsShare.appex`), выровненные орбиты, более просторное стартовое окно и плавное масштабирование при изменении размера окна.
- **Отправка из буфера обмена в 1 клик и мультиотправка:** скопируйте файл, несколько фото, папку или текст — откройте Dropls и нажмите на нужные устройства подряд.
