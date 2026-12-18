# SpredRust-repository

База шаблонов устройств и файлов загрузки для приложения [SpredRust](https://github.com/Hinderchik/SpredRust).

## Что лежит в репозитории

- `index.json` - список моделей (`version`, `updated`, `models[]` с полями `id`, `name`, `file`).
- `models/<id>.json` - профиль устройства: `fdl`, `brom`, `backup_partitions`, `flash_partitions`, `instructions`, `notes`.
- `downloads.json` - манифест ресурсов: пути и SHA-256 для `spd_dump` и FDL-файлов.
- `bin/linux-x86_64/spd_dump` - сборка `spd_dump` для Linux x86_64 (исходники: <https://github.com/TomKing062/spd_dump>).
- `fdl/` - FDL-образы и `custom_exec_no_verify` для моделей из базы.

Приложение SpredRust при старте и перед бэкапом или прошивкой само скачивает отсутствующие `spd_dump` и FDL из этого репозитория (ветка `main`, raw-ссылки) в `~/.local/share/spredrust/bin/` и `~/.local/share/spredrust/fdl/`, проверяет SHA-256 из `downloads.json` и выставляет `spd_dump` права на запуск.

## Как добавить модель

1. Создайте `models/<id>.json` по образцу существующих.
2. Добавьте запись в `index.json`.
3. Если модели нужны новые FDL-файлы, положите их в `fdl/` и добавьте в `downloads.json` с SHA-256.
