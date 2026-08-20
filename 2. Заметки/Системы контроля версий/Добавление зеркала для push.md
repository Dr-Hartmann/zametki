# Добавление зеркала для push

```sh
# Проверить список текущих удалённых репозиториев и их URL
git remote -v

# Удалить старую привязку к репозиторию origin
git remote remove origin

# Добавить новый основной репозиторий origin для скачивания и отправки
git remote add origin <основной URL>

# Добавить URL зеркала в список адресов для одновременной отправки (push)
git remote set-url --add --push origin <URL зеркала>

# Добавить основной URL в список отправки, чтобы пушить в оба места сразу
git remote set-url --add --push origin <основной URL>

# Связать локальную ветку с origin и отправить изменения в оба репозитория
git push --set-upstream origin main
```

## Источники

[^1]: [[Git]]
