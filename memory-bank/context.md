# Контекст

## Цель

Запустить **Europa Universalis 5** (Windows-only) на macOS через **Sikarugir (Kegworks/Wine/GPTK)** и Steam.

## История проекта

### Первая попытка: Whisky (неудачная)
- Изначально использовался **Whisky** для запуска Windows-версии Steam
- **Проблемы:**
  - Загрузка EU5 зависала на ~1.5 GB
  - Ошибки "Failed unpacking chunk" 
  - Проблемы с network stack Wine 7.7
  - `steamwebhelper` не работал стабильно
  - Whisky больше не поддерживается

### Текущее решение: Sikarugir
- Переход на **Sikarugir (Kegworks)** - активно поддерживаемая альтернатива Whisky
- **Преимущества:**
  - Новые версии Wine (лучше network stack)
  - Активная поддержка и обновления
  - Оптимизация для Apple Silicon
  - Выбор рендереров (DXVK/DXMT)

## Ключевые ограничения

- **macOS не поддерживается нативно** для EU5 → требуется слой совместимости (Sikarugir/CrossOver) или облако
- **Steam под Wine** часто ломается из‑за `steamwebhelper`/CEF и сетевых особенностей
- **Network stack Wine** имеет проблемы с большими потоками данных и chunk'ами Steam

## Текущий подход

1. **Sikarugir** - обертка над Wine/GPTK для macOS
2. **Windows Steam** - установка через Wine обертку
3. **Winetricks компоненты** - vcrun2019, dotnet48, corefonts для совместимости
4. **Параметры запуска Steam** - `-tcp -no-cef-sandbox -cef-force-32bit -allosarches`

## Альтернативные решения

1. **CrossOver** (~$60) - коммерческое решение с Wine 9+
2. **Облачный гейминг** - GeForce Now, Shadow и т.д.
3. **Нативный Steam macOS** - для других игр, но EU5 только Windows
