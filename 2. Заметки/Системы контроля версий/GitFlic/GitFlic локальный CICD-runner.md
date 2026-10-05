# GitFlic локальный CICD

1. [[GitFlic развернуть локально]] через официальные `compose.yaml` для `gitflic-server` и `gitflic-runner` 
2. `docker pull registry.gitflic.ru/company/gitflic/gitflic-runner-helper:4.6.1` или требуемую версию
3. В них установить жёсткие одинаковые версии сборок.
4. В .env поменять адреса, если нужно.
5. В настройках Docker Engine:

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
REG_URL: "<ADRES>"
REG_TOKEN: "<TOKEN>"
NAME: "my-runner"

DIDENABLE: true
PRIVILEGED: true
```

## Источники

[^1]: [Git](../Git.md)
