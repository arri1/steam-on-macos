# Troubleshooting

## История проблем с Whisky (решенные через переход на Sikarugir)

### Симптом: `steamwebhelper is not responding` (Whisky)

**Статус**: ✅ Решено переходом на Sikarugir

**Что пробовали (Whisky):**
- Перезапуск с отключением sandbox (в диалоге Steam)
- Запуск Steam с: `-no-cef-sandbox`, `-cef-force-32bit`, `-allosarches`
- Установка компонентов через Winetricks (vcrun2019, dotnet48, corefonts)

**Решение:**
- Переход на **Sikarugir** с новыми версиями Wine
- Новые версии Wine имеют лучше поддержку CEF/steamwebhelper

### Симптом: зависание на `wine64-preloader` (Whisky)

**Статус**: ✅ Решено переходом на Sikarugir

**Что пробовали (Whisky):**
- Убивать процессы `steam.exe`/`wine64-preloader` и запускать заново
- Параметры `-no-cef-sandbox`, `-bigpicture`
- Установка `d3dcompiler_47` через Winetricks

**Решение:**
- Переход на **Sikarugir** с оптимизацией для Apple Silicon
- Новые версии Wine лучше работают с preloader на Apple Silicon

### Симптом: Steam не докачивает файлы (зависает примерно на 1.5 GB)

**Статус**: ⏳ Ожидается решение через Sikarugir

**Проблема (Whisky):**
- Загрузка EU5 зависала на ~1.5 GB
- Ошибки "Failed unpacking chunk" в логах
- Проблемы с network stack Wine 7.7

**Возможные причины:**
- **CDN/сеть**: проблемы доступа к хостам раздачи Steam
- **Network stack Wine 7.7**: проблемы с большими потоками данных и chunk'ами
- **Регион/маршрутизация**: проблемный Download Region
- **UDP/QUIC особенности**: в Wine иногда хуже → нужно `-tcp`
- **Кэш/поврежденные partial файлы**: зависание на возобновлении

**Решение (Sikarugir):**
- ✅ **Новые версии Wine** - лучше network stack
- ✅ **Улучшенная поддержка chunk'ов** - лучше распаковка Steam chunk'ов
- ✅ **Активные обновления** - регулярные исправления проблем

**Если проблема останется в Sikarugir:**

1. **Steam Settings → Downloads**
   - Сменить Download Region (несколько вариантов: Germany, Netherlands, US East)
   - `Clear Download Cache`
   - Ограничить скорость: 5-10 MB/s

2. **Параметры запуска Steam:**
   - `-tcp` (только TCP, без UDP)
   - `-no-cef-sandbox`
   - `-cef-force-32bit`
   - `-allosarches`

3. **Очистить кэш Steam:**
   - `steamapps/downloading`
   - `AppData/Local/Steam/depotcache`, `htmlcache`, `logs`

4. **Проверить доступность CDN:**
   - `ping steamcontent.com`
   - Проверить маршрутизацию

5. **Если продолжит зависать:**
   - Перейти на **CrossOver** (~$60, Wine 9+)
   - Или **облако** (GeForce Now/Boosteroid/Shadow PC)

## Проблемы с компонентами Winetricks

### Конфликт `vcrun2022` с `vcrun2019`

**Наблюдали ошибку (Whisky):**
```
vcrun2022 conflicts with vcrun2019, which is already installed
```

**Что это значит:**
- Winetricks запрещает одновременную установку этих версий в одном префиксе без `--force`
- Для Steam часто достаточно `vcrun2019` (но некоторые сценарии могут требовать 2022)

**Риски `--force`:**
- Можно сломать уже работающие зависимости
- Получить «полубитое» состояние префикса

**Рекомендация для Sikarugir:**
- Установить только `vcrun2019` (или `vcrun2022`, если требуется)
- Не использовать `--force` без необходимости
- Доустановить: `corefonts`, `dotnet48`, `d3dcompiler_47`

## Потенциальные проблемы с Sikarugir

### Если Sikarugir не запускается

1. **Проверить установку:**
   ```bash
   brew list --cask sikarugir
   test -d "/Applications/Sikarugir Creator.app"
   ```

2. **Требования:**
   - macOS Sonoma или новее
   - Apple Silicon (M1/M2/M3) - предпочтительно
   - Rosetta 2 (может потребоваться для GUI)

### Если Wine движок не устанавливается

1. **Проверить интернет-соединение**
2. **Попробовать другой Wine движок** (WS12WineCX разные версии)
3. **Проверить логи Sikarugir**

### Если Steam не запускается в обертке

1. **Проверить компоненты Winetricks:**
   - `vcrun2019` или `vcrun2022`
   - `dotnet48`
   - `corefonts`
   - `d3dcompiler_47`

2. **Проверить параметры запуска:**
   - `-tcp -no-cef-sandbox -cef-force-32bit -allosarches`

3. **Проверить графический режим:**
   - Для Apple Silicon: D3DMetal (DXMT)
   - Для Intel Mac: DXVK

## Общие рекомендации

1. **Всегда начинайте с чистого префикса** при настройке Sikarugir
2. **Устанавливайте компоненты последовательно** через Winetricks
3. **Используйте параметры запуска Steam** для стабильности
4. **Проверяйте логи** при проблемах
5. **Обращайтесь к документации Sikarugir** для специфичных проблем

## Альтернативные решения

Если Sikarugir не решает проблемы:

1. **CrossOver** (~$60)
   - Wine 9.0+
   - Техническая поддержка
   - Регулярные обновления

2. **Облачный гейминг**
   - GeForce Now
   - Boosteroid
   - Shadow PC

3. **Game Porting Toolkit напрямую**
   - Для продвинутых пользователей
   - Сложная настройка
   - Нет GUI
