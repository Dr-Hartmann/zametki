
## Обычный Python


| Команда                   | Действие                                    |
| ------------------------- | ------------------------------------------- |
| `python -m venv env`      | Создать виртуальное окружение в папке `env` |
| `source env/bin/activate` | Активировать окружение (Linux/macOS)        |
| `env\Scripts\activate`    | Активировать окружение (Windows)            |
| `deactivate`              | Деактивировать окружение                    |

## Портативная версия (python-embed)

Для всех команд нужно использовать -- ".\python.exe -m pip ..."

```shell
.\python.exe -m pip install virtualenv # установка нужных пакетов
.\python.exe -m virtualenv <folder> # создание окружения
cd <folder>/Scripts && activate && cd ../../ # запуск созданной среды (из той же папки)
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py # скачать локально pip
python.exe get-pip.py # запустить локальный pip
```


---

## Ссылки

[^1]: [[Python]]
[^2]:
