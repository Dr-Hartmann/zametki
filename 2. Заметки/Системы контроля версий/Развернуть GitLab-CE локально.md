# Развернуть GitLab-CE локально

1. Установить Docker
2. Написать compose.yaml:

```yaml
services:
  gitlab:
    image: gitlab/gitlab-ce:18.8.5-ce.0
    container_name: gitlab
    restart: always
    hostname: "gitlab.local"
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://localhost:8929'
        gitlab_rails['gitlab_shell_ssh_port'] = 2424
    ports:
      # - '80:80'
      - "8929:8929"
      - "443:443"
      # - '22:22'
      - "2424:22"
    volumes:
      - "gitlab-config:/etc/gitlab"
      - "gitlab-logs:/var/log/gitlab"
      - "gitlab-data:/var/opt/gitlab"
    shm_size: "256m"

volumes:
  gitlab-config:
  gitlab-logs:
  gitlab-data:
```

3. docker compose up -d
4. После запуска контейнера (около 5 минут) перейти по адресу `http://localhost:8929`
5. Пользователь: `root`. Пароль достать командой:
```shell
docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
```
6. Создать удалённый репозиторий
7. `git init` локального проекта
8. `git branch -M main`
9. `git remote add origin <http://localhost:8929/root/cicdexample>`
10. `git push -u origin main`


При необходимости можно достать свой [[SSH-ключ|SSH-ключ]] и вписать в профиль.

Регистрация раннера
