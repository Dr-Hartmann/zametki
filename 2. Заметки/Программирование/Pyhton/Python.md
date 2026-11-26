# Python

https://mouseml.github.io/blog/

## Установка

### [Windows](../../Операционные%20системы/Windows/Windows.md)

```shell
winget install Python.Python.3.13 --scope user --force --override "PrependPath=1 Include_pip=1"
python --version
```

### [Ubuntu](../../Операционные%20системы/Linux/Ubuntu/Ubuntu.md)

```sh
...
```

## Основные команды Python

| Команда            | Действие                               |
| ------------------ | -------------------------------------- |
| `python`           | Запустить интерактивную консоль Python |
| `python --help`    | Справка по Python                      |
| `python script.py` | Выполнить файл `script.py`             |

## Полезные команды

| Команда                                            | Действие                                                  |
| -------------------------------------------------- | --------------------------------------------------------- |
| `python -m http.server`                            | Запустить простой HTTP-сервер на порту 8000               |
| `python -m timeit 'code'`                          | Измерить время выполнения кода                            |
