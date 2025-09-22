# Python
## Основные команды Python

| Команда            | Действие                               |
| ------------------ | -------------------------------------- |
| `python`           | Запустить интерактивную консоль Python |
| `python --help`    | Справка по Python                      |
| `python --version` | Показать текущую версию Python         |
| `python script.py` | Выполнить файл `script.py`             |

## Работа с pip (менеджер пакетов)

| Команда                               | Действие                                                          |
| ------------------------------------- | ----------------------------------------------------------------- |
| `python -m pip install --upgrade pip` | Обновить pip                                                      |
| `python -m pip list --outdated`       | Показать список устаревших пакетов                                |
| `pip --help`                          | Справка по pip                                                    |
| `pip install package`                 | Установить пакет `package`                                        |
| `pip install -r requirements.txt`     | Установить зависимости из файла `requirements.txt`                |
| `pip uninstall package`               | Удалить пакет `package`                                           |
| `pip list`                            | Список установленных пакетов                                      |
| `pip freeze`                          | Список пакетов (формат для `requirements.txt`)                    |
| `pip freeze > requirements.txt`       | Сохранить список всех пакетов окружения в файл `requirements.txt` |
| `pip show package`                    | Информация о пакете `package`                                     |
| `pip search package`                  | Поиск пакета (может быть отключено в новых версиях)               |

## Виртуальные окружения

| Команда                   | Действие                                    |
| ------------------------- | ------------------------------------------- |
| `python -m venv env`      | Создать виртуальное окружение в папке `env` |
| `source env/bin/activate` | Активировать окружение (Linux/macOS)        |
| `env\Scripts\activate`    | Активировать окружение (Windows)            |
| `deactivate`              | Деактивировать окружение                    |

## Полезные команды

| Команда                                            | Действие                                                  |
| -------------------------------------------------- | --------------------------------------------------------- |
| `python -m http.server`                            | Запустить простой HTTP-сервер на порту 8000               |
| `python -m timeit 'code'`                          | Измерить время выполнения кода                            |
| `pip install pipreqs`                              | Установить библиотеку для сохранения используемых пакетов |
| `pipreqs . --force`                                | Сохранить список пакетов, использующихся в проекте        |
| `pipreqs --force --encoding utf-8 --mode no-pin .` | Список пакетов последних версий                           |

## Настройка окружения

Для всех команд нужно использовать -- ".\python.exe ..."

Для "pip" -- ".\python.exe -m pip ..."

Для настройки portable-python (python-embed):

bash:

•      curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py

•      python.exe get-pip.py

.\python.exe -m pip list

•      .\python.exe -m pip install virtualenv — установка нужных пакетов

•      .\python.exe -m virtualenv <folder> — создание окружения

•      cd <folder>/Scripts && activate && cd ../../ — запуск созданной среды (из той же папки)

•      curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py — скачать локально pip

•      python.exe get-pip.py – запустить локальный pip

•      python AutoCvat.py --img_folder="images" --weights=yolo11m-seg.pt –yaml_pth=config.yaml ([https://github.com/BelickNicko/AutoCVAT](https://github.com/BelickNicko/AutoCVAT))