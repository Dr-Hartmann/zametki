# GitLab развернуть локально

1. Установить [Docker](../../../../Контейнеры/Docker.md)
2. Написать compose.yaml
3. `docker compose up -d`
4. После запуска контейнера (около 5 минут) перейти по адресу `http://localhost:8929`
5. Пользователь: `root`. Пароль достать командой:
```shell
docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
```
6. Создать удалённый репозиторий
7. `git init` локального проекта
8. `git branch -M main` (переименовать согласно политикам хостинга)
9. `git remote add origin <http://localhost:8929/root/cicdexample>`
10. `git push -u origin main`

При необходимости можно достать свой [[../SSH-ключ|SSH-ключ]] и вписать в профиль.

## Регистрация раннера

...

## Источники

[^1]: [Git](../Git.md)
[^2]: https://habr.com/ru/companies/otus/articles/904236/
