# Docker и архивированные образы

## Создать архив образа

```sh
docker save -o postgres.tar postgres:18-alpine postgres:16-alpine
```

## Загрузить в Docker локальный архивированный образ

```sh
docker load -i postgres.tar
```

## Источники

[^1]: https://docs.docker.com/reference/cli/docker/image/save/
