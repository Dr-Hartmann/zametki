# Docker

Стандарт в индустрии на сегодняшний день — это использовать виртуальные машины для запуска приложений. Виртуальные машины запускают приложения внутри гостевой операционной системы, которая работает на виртуальном железе основной операционной системы сервера.

Виртуальные машины отлично подходят для полной изоляции процесса для приложения: почти никакие проблемы основной операционной системы не могут повлиять на софт гостевой ОС, и наоборот. Но за такую изоляцию приходится платить. Существует значительная вычислительная нагрузка, необходимая для виртуализации железа гостевой ОС.

Контейнеры используют другой подход: они предоставляют схожий с виртуальными машинами уровень изоляции, но благодаря правильному задействованию низкоуровневых механизмов основной операционной системы делают это с в разы меньшей нагрузкой.

> Docker - программное обеспечение для автоматизации развёртывания и управления приложениями в среде виртуализации на уровне операционной системы; позволяет «упаковать» приложение со всем его окружением и зависимостями в контейнер, а также предоставляет среду по управлению контейнерами.

Рекомендуется работать с докером через командную строку. Нужна подсистема Linux (WSL2). Возможно придётся включить виртуальные машины.

1. `wsl --version` - проверить версию WSL, иначе скачать.
2. Скачать Docker с [официального сайта](https://docs.docker.com/desktop/setup/install/windows-install/) и установить.

## Get Started

```shell
docker run -d -p 8080:8080 docker/welcome-to-docker
```

| Команда                                                | Действие                                                                            |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| `docker run -it ubuntu`                                | запуск (скачивание) дистрибутива Ubuntu                                             |
| `docker build -t my-image .`                           | для сборки образа **my-image**; перейти в каталог с Dockerfile                      |
| `docker run --rm my-image bash`                        | проверка с заходом в консоль (`CMD` не сработает)                                   |
| `docker run -it --rm -v D:/docker-work:/data my-image` | запуск с монтированием локальной директории во время работы образа (`ls -lh /data`) |
|                                                        |                                                                                     |
|                                                        |                                                                                     |
|                                                        |                                                                                     |
|                                                        |                                                                                     |

## Проверить установлен ли Docker

```shell
docker -v
docker compose version
```


docker buildx build -t myapp:prod -f Dockerfile --dockerignore .dockerignore .

## Docker-compose

docker compose up -d

netstat -tuln

## Dockerignore


...


## Dockerfile

Docker может автоматически создавать образы, считывая инструкции из Dockerfile.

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

```dockerfile
FROM python:slim
RUN apt-get update && apt-get install -y gcc && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

CMD ["tree", "/app"]
```
