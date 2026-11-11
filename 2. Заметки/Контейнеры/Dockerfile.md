# Dockerfile

[Docker](Docker.md) может автоматически создавать образы, считывая инструкции из Dockerfile.

> **Dockerfile** — это текстовый документ, содержащий все команды, которые пользователь может вызвать в командной строке для создания образа.

| Команда                                                                             | Действие                                                                                                                                                                                                         |
| ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`ADD`](https://docs.docker.com/reference/dockerfile/#add)                          | копирует файлы и папки в контейнер, может распаковывать локальные .tar-файлы                                                                                                                                     |
| [`ARG`](https://docs.docker.com/reference/dockerfile/#arg)                          | задаёт переменные для передачи Docker во время сборки образа                                                                                                                                                     |
| [`CMD`](https://docs.docker.com/reference/dockerfile/#cmd)                          | запуск приложения, выполняется при старте контейнера, но может быть переопределён при запуске образа (для скриптов и сервисов с опцией запуска)                                                                  |
| [`COPY`](https://docs.docker.com/reference/dockerfile/#copy)                        | копирование файлов из директории проекта в контейнер                                                                                                                                                             |
| [`ENTRYPOINT`](https://docs.docker.com/reference/dockerfile/#entrypoint)            | предоставляет обязательную команду с аргументами для вызова во время выполнения контейнера; аргументы не переопределяются, а при попытке -- просто добавляются (для контейнеров как "инструментов" или сервисов) |
| [`ENV`](https://docs.docker.com/reference/dockerfile/#env)                          | устанавливает переменные среды, которые будут доступны внутри контейнера                                                                                                                                         |
| [`EXPOSE`](https://docs.docker.com/reference/dockerfile/#expose)                    | указывает, какие порты будет использовать контейнер, но не пробрасывает их автоматически                                                                                                                         |
| [`FROM`](https://docs.docker.com/reference/dockerfile/#from)                        | указывает исходный образ, на котором будет строиться контейнер; Docker загружает его из реестра (Docker Hub)                                                                                                     |
| [`HEALTHCHECK`](https://docs.docker.com/reference/dockerfile/#healthcheck)          | Check a container's health on startup.                                                                                                                                                                           |
| [`LABEL`](https://docs.docker.com/reference/dockerfile/#label)                      | описывает метаданные, например — сведения о том, кто создал и поддерживает образ.                                                                                                                                |
| [`MAINTAINER`](https://docs.docker.com/reference/dockerfile/#maintainer-deprecated) | Specify the author of an image.                                                                                                                                                                                  |
| [`ONBUILD`](https://docs.docker.com/reference/dockerfile/#onbuild)                  | Specify instructions for when the image is used in a build.                                                                                                                                                      |
| [`RUN`](https://docs.docker.com/reference/dockerfile/#run)                          | выполнение команд в процессе сборки (например, установка пакетов)                                                                                                                                                |
| [`SHELL`](https://docs.docker.com/reference/dockerfile/#shell)                      | Set the default shell of an image.                                                                                                                                                                               |
| [`STOPSIGNAL`](https://docs.docker.com/reference/dockerfile/#stopsignal)            | Specify the system call signal for exiting a container.                                                                                                                                                          |
| [`USER`](https://docs.docker.com/reference/dockerfile/#user)                        | Set user and group ID.                                                                                                                                                                                           |
| [`VOLUME`](https://docs.docker.com/reference/dockerfile/#volume)                    | Create volume mounts.                                                                                                                                                                                            |
| [`WORKDIR`](https://docs.docker.com/reference/dockerfile/#workdir)                  | задает рабочую директорию внутри контейнера, где будут выполняться остальные команды                                                                                                                             |

## [pip](../Программирование/Pyhton/pip.md)

```dockerfile
FROM python:slim
RUN apt-get update && apt-get install -y gcc && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

CMD ["tree", "/app"]
```

## [uv](../Программирование/Pyhton/uv.md)

```dockerfile
# Install uv
FROM python:3.12-slim
# FROM python:3.12-slim-trixie
# ? best practice to pin to a specific uv version
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

# Disable development dependencies
ENV UV_NO_DEV=1

# Change the working directory to the `app` directory
WORKDIR /app

# Install dependencies
RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=uv.lock,target=uv.lock \
    uv sync --frozen --no-install-project

# # OR If you're using a workspace
# RUN --mount=type=cache,target=/root/.cache/uv \
#     --mount=type=bind,source=uv.lock,target=uv.lock \
#     uv sync --frozen --no-install-workspace

# Copy the project into the image
COPY . /app

# Sync the project
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --locked

# Presuming there is a `my_app` command provided by the project
CMD ["uv", "run", "project_name"]
```

docker buildx build -t myapp:prod -f Dockerfile --dockerignore .dockerignore .
