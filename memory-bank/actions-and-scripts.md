# Действия и скрипты

## Текущие скрипты проекта

### Активные скрипты (2025-01-17):

1. **`setup_sikarugir_eu5.sh`** ⭐
   - Основной скрипт для настройки Sikarugir
   - Пошаговая инструкция по установке Steam и компонентов
   - Настройка параметров запуска Steam

## Удаленные скрипты Whisky

Все скрипты, связанные с неудачными попытками на Whisky, были удалены:

### Удаленные скрипты запуска:
- `launch_steam.sh` - запуск Steam в Whisky bottle
- `launch_steam_gui.sh` - GUI запуск через Whisky
- `launch_steam_no_hang.sh` - запуск без зависаний
- `launch_steam_stable_download.sh` - запуск с `-tcp`

### Удаленные скрипты исправления:
- `fix_steam.sh` - исправление Steam в Whisky
- `fix_preloader.sh` - исправление preloader
- `fix_all.sh` - комплексное исправление
- `fix_content_issue.sh` - исправление проблем с контентом
- `fix_download.sh` - исправление загрузки
- `fix_download_hang.sh` - исправление зависаний загрузки
- `fix_download_connection.sh` - исправление соединения

### Удаленные скрипты установки:
- `install_components.sh` - установка компонентов через Winetricks
- `install_components_step_by_step.sh` - пошаговая установка
- `install_missing_components.sh` - установка недостающих компонентов
- `quick_install.sh` - быстрая установка
- `check_components.sh` - проверка компонентов

### Удаленные скрипты диагностики:
- `diagnose.sh` - диагностика окружения
- `diagnose_download_issues.sh` - диагностика проблем загрузки
- `debug_launch.sh` - отладка запуска
- `check_download_status.sh` - проверка статуса загрузки

### Удаленные скрипты обновления:
- `upgrade_wine_risky.sh` - неудачная попытка обновления Wine в Whisky
- `remove_whisky.sh` - удаление Whisky (выполнено)

### Удаленная документация:
- `WHY_WHISKY_ISSUES.md` - почему проблемы с Whisky
- `UPDATE_WINE_WHISKY.md` - обновление Wine в Whisky
- `WHY_NOT_UPDATE_WINE.md` - почему не обновлять Wine
- `WHISKY_REMOVED.md` - статус удаления Whisky
- `README.md` - старая документация
- `ALTERNATIVES.md` - альтернативы (устарело)
- `FIX_DOWNLOAD.md` - исправление загрузки (устарело)

## Документация (активная)

1. **`KEGWORKS_INFO.md`**
   - Полная информация о Sikarugir/Kegworks
   - Сравнение с Whisky
   - Инструкции по установке и использованию

2. **`GPTK_DIRECT_USAGE.md`**
   - Информация об использовании Game Porting Toolkit напрямую
   - Для справки (не рекомендуется для обычных пользователей)

## Следующие шаги

1. Открыть **Sikarugir Creator**
2. Следовать инструкциям из `setup_sikarugir_eu5.sh`
3. Установить Wine движок и создать обертку для Steam
4. Протестировать загрузку Europa Universalis 5

## Важные заметки

- **Все скрипты Whisky удалены** - проект полностью перешел на Sikarugir
- **Whisky полностью удален** - освобождено ~13GB дискового пространства
- **Активная разработка** - Sikarugir активно поддерживается, в отличие от Whisky
- **Новые версии Wine** - должны решить проблемы с network stack и загрузкой
