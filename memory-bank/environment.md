# Окружение

## Система

- **OS**: macOS 14.4 (Sonoma), build 23E214
- **CPU arch**: arm64 (Apple Silicon)
- **CPU**: 14 cores (logical 14)
- **RAM**: 36 GB
- **Homebrew**: `/opt/homebrew/bin/brew`

## Установленное ПО

### Активное (2025-01-17):

1. **Steam (macOS нативный)**
   - Установлен: `/Applications/Steam.app`
   - Используется для других игр (не для EU5, т.к. нет macOS версии)

2. **Sikarugir (Kegworks)** ⭐
   - Установлен через Homebrew: `brew install --cask sikarugir`
   - Путь: `/Applications/Sikarugir Creator.app`
   - Homebrew tap: `Sikarugir-App/sikarugir`
   - Статус: Установлен, требует настройки

3. **Winetricks**
   - Установлен через Homebrew: `brew install winetricks`
   - Используется для установки Windows компонентов

### Удаленное (2025-01-17):

1. **Whisky** ❌
   - Полностью удален (приложение, bottles, данные)
   - Освобождено ~13GB дискового пространства
   - Причина удаления: неудачные попытки, устаревший Wine 7.7, отсутствие поддержки

## Информация о Whisky (удалено, для справки)

- **Версия**: 2.3.5
- **Wine**: 7.7 (устаревшая)
- **Bottle**: `eu5` (Windows 10)
- **UUID**: `ECEB079A-5532-4929-A364-A6136F9B9E07`
- **Путь**: `~/Library/Containers/com.isaacmarovitz.Whisky/Bottles/...`
- **Steam**: `C:\Program Files (x86)\Steam\steam.exe` (внутри bottle)

## Проект gameTool

- **Рабочая директория**: `/Users/gosha/Projects/gameTool`
- **Скрипты**: Только `setup_sikarugir_eu5.sh` (активный)
- **Документация**: `KEGWORKS_INFO.md`, `GPTK_DIRECT_USAGE.md`
- **Memory bank**: `/Users/gosha/Projects/gameTool/memory-bank/`

## Важные пути Sikarugir

- **Приложение**: `/Applications/Sikarugir Creator.app`
- **Обертки (wrappers)**: Создаются через Sikarugir Creator
- **Wine движки**: Устанавливаются через Sikarugir Creator (WS12WineCX и др.)

## Следующие шаги для настройки

1. Открыть **Sikarugir Creator**
2. Установить **Wine движок** (WS12WineCX 23.7.1 или новее)
3. Создать **обертку для Steam**
4. Установить **компоненты через Winetricks** (vcrun2019, dotnet48, corefonts)
5. Настроить **параметры запуска Steam**
