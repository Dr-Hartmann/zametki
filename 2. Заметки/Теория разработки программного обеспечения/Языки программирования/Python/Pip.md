> **Pip (Package Installer for Python)** — стандартная система управления пакетами для Python, с помощью которой разработчики устанавливают, обновляют и удаляют сторонние библиотеки.

## Если нет pip

```shell
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py # скачать локально pip
python.exe get-pip.py # запустить локальный pip
```

## Команды

| Команда                                                                     | Действие                                                          |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `python -m pip install --upgrade pip`                                       | Обновить pip                                                      |
| `python -m pip list --outdated`                                             | Показать список устаревших пакетов                                |
| `pip --help`                                                                | Справка по pip                                                    |
| `pip install package`                                                       | Установить пакет `package`                                        |
| `pip install -r requirements.txt`                                           | Установить зависимости из файла `requirements.txt`                |
| `pip uninstall package`                                                     | Удалить пакет `package`                                           |
| `pip list`                                                                  | Список установленных пакетов                                      |
| `pip show package`                                                          | Информация о пакете `package`                                     |
| `pip search package`                                                        | Поиск пакета (может быть отключено в новых версиях)               |
| `pip freeze > requirements.txt / pip install --upgrade -r requirements.txt` | Обновить все пакеты                                               |
|                                                                             |                                                                   |

---

## Ссылки

[^1]: [[Python]]
[^2]:
