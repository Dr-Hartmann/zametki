> ***Эксперименты*** - это ...


## Установка

| Команда              | Действие  |
| -------------------- | --------- |
| `pip install mlflow` | установка |
| `mlflow ui`          | запуск    |

## Основные команды

| Команда            | Действие                                                               |
| ------------------ | ---------------------------------------------------------------------- |
| `mlflow --help`    | Справка по MLflow                                                      |
| `mlflow --version` | Показать версию MLflow                                                 |
| `mlflow ui`        | Запуск веб-интерфейса MLflow (по умолчанию на `http://127.0.0.1:5000`) |
| `mlflow run <uri>` | Запуск MLflow проекта (например, из Git-репозитория или папки)         |

## Работа с экспериментами

| Команда | Действие |
|---------|----------|
| `mlflow experiments create -n <name>` | Создать эксперимент |
| `mlflow experiments list` | Список всех экспериментов |
| `mlflow experiments delete --experiment-id <id>` | Удалить эксперимент |

## Работа с запусками (runs)

| Команда | Действие |
|---------|----------|
| `mlflow run .` | Запустить текущий проект с MLflow |
| `mlflow run <git-repo>` | Запустить проект из Git |
| `mlflow runs list` | Список всех запусков |
| `mlflow runs delete --run-id <id>` | Удалить запуск |

## Логирование параметров, метрик и артефактов (через Python API)

| Код | Действие |
|-----|----------|
| `mlflow.log_param("param_name", value)` | Логирование параметра |
| `mlflow.log_metric("metric_name", value)` | Логирование метрики |
| `mlflow.log_artifact("file.txt")` | Сохранение артефакта (например, файл) |
| `mlflow.log_dict({"key": "value"}, "config.json")` | Сохранение словаря как артефакт |
| `mlflow.start_run(): ... mlflow.end_run()` | Запуск и завершение сессии эксперимента |

## Работа с моделями

| Команда | Действие |
|---------|----------|
| `mlflow models serve -m <model-path> -p 1234` | Запуск REST API для модели |
| `mlflow models predict -m <model-path> -i input.json -o output.json` | Локальный прогноз с моделью |
| `mlflow models list` | Список моделей |
| `mlflow models delete -m <name>/<version>` | Удалить модель |

## Registry (реестр моделей)

| Команда | Действие |
|---------|----------|
| `mlflow models register -m <model-path> -n <model-name>` | Зарегистрировать модель |
| `mlflow models list --name <model-name>` | Показать версии модели |
| `mlflow models transition --version <n> --stage Staging -n <model-name>` | Перевести модель в стадию "Staging" |
| `mlflow models transition --version <n> --stage Production -n <model-name>` | Перевести модель в "Production" |



---

## Ссылки

[^1]: [[Понятие экспериментов]]
[^2]: [[../Примеры/Пример простой нейронной сети на Python|Пример простой нейронной сети на Python]]
[^3]: 

