# SpredRust-repository

База шаблонов устройств для приложения [SpredRust](https://github.com/Hinderchik/SpredRust).

- `index.json` — список моделей (`version`, `updated`, `models[]` с полями `id`, `name`, `file`).
- `models/<id>.json` — профиль устройства: `fdl`, `brom`, `backup_partitions`, `flash_partitions`, `instructions`, `notes`.

Для добавления модели создайте `models/<id>.json` и добавьте запись в `index.json`.
