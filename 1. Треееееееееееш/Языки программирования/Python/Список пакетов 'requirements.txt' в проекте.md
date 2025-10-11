|                                 | Список пакетов (формат для `requirements.txt`)                    |
| ------------------------------- | ----------------------------------------------------------------- |
| `pip freeze > requirements.txt` | Сохранить список всех пакетов окружения в файл `requirements.txt` |
```shell
# Список всех пакетов окружения (в консоль)
pip freeze
# Сохранить список всех пакетов окружения в файл `requirements.txt`
pip freeze > requirements.txt
```

```shell
pip install pipreqs
# Сохранить список пакетов, использующихся в проекте
pipreqs --force
# Сохранить список пакетов проекта без версий
pipreqs --force --encoding=utf-8 --mode no-pin .
```



---

## Ссылки

[^1]: [[Python]]
[^2]:
