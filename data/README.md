# Данные проекта ChargeMap (Вариант 11, Уфа)

## Структура папок
- `data/raw/` — сырые данные из OpenStreetMap (хранятся на общем Google Диске `pm-lab-11-ola`, в Git не коммитятся).
- `data/manual/` — небольшие таблицы ручного сбора (например, численность населения по районам Уфы) — хранятся в репозитории и копируются в `pm-lab-11-ola/data/manual/` на Google Диске.
- `data/processed/` — очищенные слои после ноутбука `02_data_profiling.ipynb`.

## Как воспроизвести загрузку данных (Google Colab)
1. Получите доступ (роль «Редактор») к общей папке **`pm-lab-11-ola`** на Google Диске.
2. В разделе «Доступные мне» нажмите правой кнопкой по `pm-lab-11-ola` → **Упорядочить → Добавить ярлык → Мой диск** (или создайте пустую тестовую папку в «Моём диске» для проверки воспроизводимости).
3. При наличии таблиц в `data/manual/` репозитория скопируйте их в `pm-lab-11-ola/data/manual/` на Google Диске.
4. Откройте в Google Colab ноутбук `notebooks/01_data_collection.ipynb` из репозитория `spag229-maker/pm-lab-11-ola`.
5. Убедитесь, что в ячейке настройки указано `PROJECT_FOLDER = "pm-lab-11-ola"` (или имя вашей тестовой папки), `PLACE = "Уфа, Россия"`, слои `charging_stations` (`amenity=charging_station`) и `residential`.
6. Выберите **Среда выполнения → Выполнить все** и разрешите доступ к Google Диску.
7. После завершения в `pm-lab-11-ola/data/raw/` появятся файлы `boundary.gpkg`, `districts.gpkg`, `charging_stations.gpkg`, `residential.gpkg` и журнал загрузки `_download_log.json`.

## Лицензия
Данные OpenStreetMap распространяются по лицензии **ODbL 1.0**. При использовании карт и таблиц указывайте: «© участники OpenStreetMap».
