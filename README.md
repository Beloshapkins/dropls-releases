# Dropls — Releases

Прямая передача файлов и папок по локальному Wi‑Fi между **Android, macOS, Windows, Linux и Web (Dropls Lite)** без облаков, сжатия и регистрации.

Сайт проекта: **[dropls.app](https://dropls.app)** · Веб-версия без установки: **[lite.dropls.app](https://lite.dropls.app/?mode=browser)** · Подробнее о Lite: **[dropls.app/ru/lite/](https://dropls.app/ru/lite/)**

## Актуальный релиз — Полный переход десктопов на Rust + Tauri v2 (`dropls-2026-12-rust`)

Все десктопные версии Dropls (**macOS, Windows и Linux**) теперь работают на едином нативном ядре **`dropls-core` на Rust** и лёгкой оболочке **Tauri v2**. Приложение стало заметно **быстрее, легче и стабильнее**.

| Платформа | Версия | Установщик / Магазин |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.9.46` | [Dropls-Mac-0.9.46-arm64.dmg](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/Dropls-Mac-0.9.46-arm64.dmg) (`7.4 МБ`) |
| **Windows** (Windows 10/11 x64) | `0.9.41` | [Dropls-Windows-0.9.41-x64-Setup.exe](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/Dropls-Windows-0.9.41-x64-Setup.exe) (`4.4 МБ`) · [Microsoft Store ↗](https://apps.microsoft.com/detail/9NQSCR02C1BR) |
| **Linux** (Ubuntu / Debian x64) | `0.9.41` | [Dropls-Linux-0.9.41-amd64.deb](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/Dropls-Linux-0.9.41-amd64.deb) (`8.1 МБ`) · [Snap Store ↗](https://snapcraft.io/dropls) |
| **Android** (Android 10+ / Android TV) | `0.9.35` | [Dropls-Android-0.9.35.apk](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/Dropls-Android-0.9.35.apk) |
| **Контрольные суммы** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-releases/releases/download/dropls-2026-12-rust/SHA256SUMS.txt) |

### Почему мы перешли на Rust и что это дало
- **В разы меньше памяти и расхода батареи:** потребление ОЗУ в фоне снизилось с **~370 МБ** до **~12–69 МБ**, а нагрузка на процессор в фоне — до **1–3%** без постоянных скачков. Ноутбук больше не греется и не садит батарею, пока Dropls ждёт файлы в фоне.
- **Компактные установщики и мгновенный запуск:** вместо тяжёлого Electron — лёгкий нативный бинарник (`4.4 МБ` на Windows, `7.4 МБ` на macOS, `8.1 МБ` на Linux).
- **Единое быстрое и стабильное ядро (`dropls-core`):** одинаковый сетевой протокол, TLS + SHA‑256, обнаружение устройств, буфер обмена и корпоративная сеть на macOS, Windows и Linux.

### Что нового в этом обновлении
- **Анимация подготовки больших файлов (macOS, Windows, Linux, Android):** пока перед отправкой считается контрольная сумма большого видео, вокруг центрального пузырька вылетают и лопаются мелкие пузырьки со статусом **«Подготовка файла…»** — сразу видно, что приложение работает, а не зависло.
- **Полная локализация трея (RU/EN):** пункты меню трея (`Open Dropls` / `Hide discovery` / `Resume discovery` / `Quit Dropls`) автоматически переключаются вслед за языком интерфейса на всех десктопах.
- **Полировка интерфейса:** аккуратная круглая кнопка закрытия в диалогах настроек, гармоничная карточка «Оформление» (выровненный цветовой круг, акцентный ползунок яркости и компактный выбор цвета), исправленная иконка в доке Linux.
- **Обновления в официальных сторах:** актуальные сборки `0.9.41` отправлены в **Snap Store** (`stable`) и **Microsoft Store**.

---

## Предыдущий релиз (`dropls-2026-12-polish`)
- Стабильные пузырьки без дублей при переключении mDNS / LAN-обнаружения.
- Отправка из буфера обмена в 1 клик и мультиотправка на несколько устройств подряд + настраиваемая позиция кнопки «Сбросить буфер».
- Пункт «Скрыть обнаружение / Возобновить обнаружение» в меню трея и папка приёма по умолчанию `Downloads/Dropls`.
