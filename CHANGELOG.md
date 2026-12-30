# История изменений / Changelog

Все заметные изменения Simpltask публикуются в этом файле.

All notable Simpltask changes are documented in this file.

---

## [0.6.0] — 2026-12-30

### Русский

#### Новый дизайн — Spatial Bento Dock

- Единая современная дизайн-система **Spatial Bento Dock** для всех окон: Launcher, Manager, Настройки, меню трея, «О программе» и мастер первоначальной настройки.
- Парящая карточка Launcher с градиентным индикатором-якорем под окном вместо «облачка с хвостом».
- **2-колоночная Bento-сетка** для закреплённых папок сверху + компактные строки файлов снизу с цветными векторными иконками по типу файла (`DIR`, `PDF`, `MD`, `ZIP`, `PNG`, `EXE` и др.).
- Встроенный мгновенный поиск в Launcher (`Ctrl+F` или просто начните печатать), клавиатурная навигация (`↑`/`↓`/`←`/`→`, `Enter`, `Alt+1–9`, `Ctrl+C` — копировать путь с уведомлением).
- Кнопки **«Добавить папку…»**, **«Добавить файл…»** и интерактивный переключатель **«Поверх»** прямо в шапке Simpltask Manager; полный отказ от эмодзи-иконок и лишних вложенных рамок.
- Компактные **Настройки с 3 вкладками** («Общие», «Оформление», «Поведение»), кастомные toggle-переключатели, segmented-кнопки и тонкие слайдеры прозрачности.
- Меню трея, окно «О программе» и мастер настройки теперь полностью адаптируются к светлой и тёмной теме Windows.

#### Исправлено и оптимизировано

- Исправлено обновление списка элементов в Launcher при повторном открытии в режиме панели задач + добавлена живая синхронизация из Manager.
- Глобальная горячая клавиша (`Alt+S`) теперь корректно открывает и скрывает Launcher (мгновенный отклик без задержки анимации).
- Исправлена гонка записи `settings.json` при ресайзе Launcher и сохранении настроек (атомарное обновление под единой блокировкой); кнопка «Сбросить размер» теперь сбрасывает и размер Manager.
- Увеличено ограничение высоты Launcher при сохранении с 700 до 900 DIP; устранены падения при `null`/`NaN` в `settings.json`.
- Усилена надёжность хранения `items.json` (мьютекс, ретраи, нормализация завершающего `\` для защиты от дубликатов папок).
- Исправлена прокрутка при ручном уменьшении окна меньше лимита видимых строк.
- Убран синхронный дисковый I/O (`Directory.Exists`/`File.Exists`) из UI-потока при отрисовке списков, вынесен UI Automation поиск кнопки панели задач в фоновый поток, заморожены кисти (`Freeze`).
- Исправлен размер нативной структуры `PropVariant` (24 байта на x64) и добавлен манифест `PerMonitorV2` DPI для Simpltask Manager.

### English

#### New Design — Spatial Bento Dock

- Unified modern **Spatial Bento Dock** visual system across all windows: Launcher, Manager, Settings, Tray Menu, About, and First-Run Setup.
- Detached floating Launcher card with a bottom anchor glow indicator replacing the legacy speech-bubble tail.
- **2-column Bento folder grid** on top paired with compact file rows underneath, featuring semantic vector icons and extension badges (`DIR`, `PDF`, `MD`, `ZIP`, `PNG`, `EXE`).
- Instant inline search in Launcher (`Ctrl+F` or just start typing), full keyboard navigation (`↑`/`↓`/`←`/`→`, `Enter`, `Alt+1–9`, `Ctrl+C` to copy path with toast feedback).
- Added **Add folder…**, **Add file…**, and an interactive **Pin** toggle directly in Simpltask Manager; replaced emoji icons and nested row shadows with crisp unified vector plates.
- Redesigned **Settings with 3 tabs** (General, Appearance, Behavior), custom toggle switches, segmented pills, and slim opacity sliders.
- Tray Menu, About, and Setup windows now fully adapt to Light and Dark themes.

#### Fixed & Optimized

- Fixed Launcher not reloading items when restored from the taskbar; added live item-change sync from Manager.
- Global hotkey (`Alt+S`) now properly toggles (opens and hides) Launcher with instant response.
- Made settings updates atomic under a single lock so Launcher resize no longer overwrites Manager settings; Reset Size now resets Manager dimensions as well.
- Raised persisted `FlyoutHeight` clamp from 700 to 900 DIP and hardened normalization against `null`/`NaN` values.
- Hardened `items.json` storage with mutex locking, retries, atomic replace, and path trailing-slash normalization.
- Fixed scrolling when a window is manually resized smaller than the visible-item limit.
- Eliminated synchronous filesystem I/O from WPF item converters on the UI thread, moved taskbar UI Automation lookup off the UI thread, froze dynamically generated brushes, fixed x64 `PropVariant` size (24 bytes), and added `PerMonitorV2` DPI manifest to Manager.

---

## [0.5.3] — 2026-08-15

### Русский

- Исправлена английская локализация и типографика мастера первоначальной настройки.
- Исправлено сохранение вручную изменённого размера окна Simpltask Manager.
- Добавлено окно «О программе» со ссылками на веб-сайт и поддержку проекта.

### English

- Fixed English first-run localization and typography.
- Fixed persistence of manually resized Manager dimensions.
- Added About window with Website and Donate actions.

---

## [0.5.2] — 2026-08-03

### Русский

#### Добавлено

- Общий лимит видимых элементов: 4, 8 или 12.
- Значение по умолчанию — 8 элементов.
- Плавная пиксельная прокрутка в Launcher и Manager.
- Собственное тёмное меню значка в трее:
  - открыть Manager;
  - открыть настройки;
  - выйти.
- Промоблок SimplNote в установщике.

#### Изменено

- Launcher и Manager автоматически подстраивают высоту под выбранный лимит.
- Manager корректно растёт вверх и остаётся в рабочей области над панелью задач.
- Все восемь элементов полностью помещаются в Manager.
- Убраны стрелки справа от элементов Launcher.
- Настройка «Поверх всех окон» применяется только к Manager.
- Папки в Launcher отображаются зелёными значками, файлы — синими.
- В Manager используются углублённые зелёные и голубые подложки.
- Значки Launcher увеличены для лучшей читаемости.
- Убран ручной выбор цветов папок и файлов.
- Уточнены размеры и отступы компактного интерфейса.

#### Исправлено

- Позиционирование Manager рядом с панелью задач.
- Рост Manager за пределы рабочей области.
- Неполное отображение восьми элементов.
- Зазоры и переполнение красной области кнопки закрытия в настройках.
- Поведение окон при разных значениях DPI и масштаба Windows.
- Ряд проблем сборки и валидации релизного пакета.

#### Совместимость

- Пользовательские элементы и настройки сохраняются при обновлении.

### English

#### Added

- A shared visible-item limit of 4, 8, or 12.
- A default limit of 8 items.
- Smooth pixel scrolling in Launcher and Manager.
- A custom dark tray menu:
  - open Manager;
  - open Settings;
  - exit.
- A SimplNote promotional block in the installer.

#### Changed

- Launcher and Manager automatically adapt their height to the selected limit.
- Manager grows upward correctly and remains inside the working area above the taskbar.
- All eight items fit completely inside Manager.
- Item arrows were removed from Launcher.
- The always-on-top setting now applies to Manager only.
- Launcher uses green folder icons and blue file icons.
- Manager uses recessed green and blue icon plates.
- Launcher icons were enlarged for improved readability.
- Manual folder and file color selection was removed.
- Compact-interface dimensions and spacing were refined.

#### Fixed

- Manager positioning near the taskbar.
- Manager growth outside the working area.
- Incomplete display of eight items.
- Gaps and overflow in the red close-button hover area.
- Window behavior across different Windows DPI and display-scaling values.
- Several release build and validation problems.

#### Compatibility

- User items and settings are preserved during upgrades.

---

## [0.5.1]

Предыдущая стабильная версия.

Previous stable release.
