# GitFlic локальный CICD

1. Скачать официальные `compose.yaml` для `gitflic-server` и `gitflic-runner`.
2. В них установить жёсткие одинаковые версии сборок.
3. В .env поменять адреса, если нужно.
4. В настройках Docker Engine:

```json
{
	// ...
  "min-api-version": "1.40" // зависит от версии GitFlic
}
```

6. Запустить контейнер GitFlic.
7. В репозитории создать агента

8. Установить переменные:

```yaml
DOCKER_REGISTRY_URL: "https://registry.gitflic.ru/"
REG_URL: "http://localhost:8088/-/runner/registration"
REG_TOKEN: "37b91148-4458-40fe-b5b0-006513756a98"
NAME: "my-runner"

DIDENABLE: true
PRIVILEGED: true
```


[[GitFlic развернуть локально]]
