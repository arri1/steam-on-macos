# Текущее состояние

## История проекта

### Исходная проблема
Запуск и загрузка **Europa Universalis 5** на macOS через Wine/Whisky для запуска Windows-версии Steam.

### Первая попытка: Whisky
- ✅ **Whisky установлен** (Wine 7.7)
- ✅ **Steam установлен** в bottle "eu5"
- ❌ **Проблемы:**
  - Загрузка Steam зависала на ~1.5 GB
  - Ошибки "Failed unpacking chunk" 
  - Проблемы с network stack Wine 7.7
  - `steamwebhelper` не работал стабильно

### Решение: Переход на Sikarugir
- ❌ **Whisky удален** (все bottles и данные - 13GB)
- ✅ **Sikarugir (Kegworks) установлен** - альтернатива Whisky
- ✅ **Преимущества Sikarugir:**
  - Новые версии Wine (лучше network stack)
  - Активная поддержка (Whisky больше не поддерживается)
  - Оптимизация для Apple Silicon
  - Выбор рендереров (DXVK/DXMT)

## Текущий статус (2025-01-17)

### Что сделано:
1. ✅ **Whisky полностью удален** (приложение, bottles, данные)
2. ✅ **Sikarugir установлен** через Homebrew (`brew install --cask sikarugir`)
3. ✅ **Все неудачные скрипты Whisky удалены**
4. ✅ **Создан скрипт настройки** `setup_sikarugir_eu5.sh`

### Что нужно сделать:
1. ⏳ **Настроить Sikarugir** для Steam:
   - Установить Wine движок (WS12WineCX 23.7.1 или новее)
   - Создать обертку для Steam
   - Установить компоненты через Winetricks (vcrun2019, dotnet48, corefonts)
   - Настроить Steam с параметрами запуска
2. ⏳ **Загрузить Europa Universalis 5** через Sikarugir
3. ⏳ **Протестировать стабильность загрузки** (должна быть лучше благодаря новым версиям Wine)

## Технические детали

### Удаленные компоненты:
- Whisky.app
- Все bottles (включая "eu5" с Steam и частично загруженной EU5)
- ~13GB данных Whisky
- Все скрипты для Whisky (16 файлов)

### Установленные компоненты:
- Sikarugir Creator.app (`/Applications/Sikarugir Creator.app`)
- Homebrew tap: `Sikarugir-App/sikarugir`

### Оставшиеся файлы проекта:
- `setup_sikarugir_eu5.sh` - инструкция по настройке Sikarugir
- `KEGWORKS_INFO.md` - информация о Sikarugir/Kegworks
- `GPTK_DIRECT_USAGE.md` - информация об использовании GPTK напрямую (для справки)
- `memory-bank/` - документация проекта

## Ожидаемые результаты

После настройки Sikarugir ожидается:
- ✅ Лучшая стабильность загрузки Steam (благодаря новым версиям Wine)
- ✅ Решение проблем с "Failed unpacking chunk"
- ✅ Улучшенный network stack для загрузки больших файлов
- ✅ Активная поддержка и обновления проекта

## Проблемы, которые решает Sikarugir

1. **Устаревший Wine 7.7 в Whisky** → Новые версии Wine в Sikarugir
2. **Проблемы с network stack** → Улучшенный network stack в новых версиях Wine
3. **Отсутствие поддержки Whisky** → Активная поддержка Sikarugir
4. **Зависания при загрузке ~1.5GB** → Должны быть решены через новые версии Wine
