# Docker

## Установка

### [Arch](../Операционные%20системы/Linux/Arch.md)

```sh
...
```

### [Ubuntu](../Операционные%20системы/Linux/Ubuntu.md)

```sh
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc | cut -f1)

### Apt

# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update

sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

### Snap

sudo snap install docker

### sudo по умолчанию

# Добавляем текущего пользователя в группу docker
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker

# Проверяем права
docker ps

# Версии

sudo docker compose version
sudo docker version

# ...
sudo systemctl status docker
sudo systemctl start docker
```

## Тестовый контейнер

```sh
# Запускаем тестовый контейнер
docker run --rm hello-world

# ???
docker run -it ubuntu bash

# Проверяем работу с сетью
docker run --rm -d --name test-nginx -p 8080:80 nginx:alpine

# Проверяем доступность
curl http://localhost:8080

# Останавливаем тестовый контейнер
docker stop test-nginx
```

## Остановить службу

```sh
# ???
systemctl list-unit-files | grep -i docker
sudo systemctl stop docker
sudo systemctl disable docker

# ???
sudo snap stop --disable docker
sudo snap start --enable docker

# ???
systemctl status docker
sudo systemctl disable --now docker.service docker.socket
```

## Команды

```sh
# список активных контейнеров
docker ps
# список неактивных контейнеров
docker ps -a

# Список всех локально сохраненных образов
docker images

# ???
docker rm ...
docker rmi ...

# остановить все контейнеры
docker stop $(docker ps -q)
```

### Базовые команды

| Команда          | Описание                                                   |
| ---------------- | ---------------------------------------------------------- |
| `docker run`     | Создать и запустить новый контейнер из образа              |
| `docker exec`    | Выполнить команду внутри запущенного контейнера            |
| `docker build`   | Собрать образ из файла `Dockerfile`                        |
| `docker bake`    | Собрать проект с помощью файла конфигурации (Bake)         |
| `docker pull`    | Скачать образ из удаленного реестра (например, Docker Hub) |
| `docker push`    | Загрузить образ в удаленный реестр                         |
| `docker login`   | Авторизоваться в удаленном реестре                         |
| `docker logout`  | Выйти из учетной записи удаленного реестра                 |
| `docker search`  | Найти образ на Docker Hub                                  |
| `docker version` | Показать информацию о версии Docker                        |
| `docker info`    | Показать системную информацию о Docker                     |

### Команды управления сущностями (Management)

|Команда|Описание|
|---|---|
|`docker builder`|Управление процессами сборки|
|`docker buildx`|Управление расширенным инструментом сборки Docker Buildx|
|`docker compose`|Управление многоконтейнерными приложениями (Docker Compose)|
|`docker container`|Управление контейнерами|
|`docker context`|Управление контекстами подключения к демону Docker|
|`docker image`|Управление образами|
|`docker manifest`|Управление манифестами и списками манифестов образов|
|`docker network`|Управление изолированными сетями|
|`docker plugin`|Управление плагинами Docker|
|`docker system`|Управление самой системой Docker (очистка, диски)|
|`docker volume`|Управление постоянными томами данных (Volumes)|

### Дополнительные команды для работы с контейнерами и образами

| Команда          | Описание                                                                    |
| ---------------- | --------------------------------------------------------------------------- |
| `docker attach`  | Подключить стандартный ввод/вывод терминала к запущенному контейнеру        |
| `docker commit`  | Создать новый образ на основе изменений в контейнере                        |
| `docker cp`      | Копировать файлы/папки между контейнером и локальной файловой системой      |
| `docker create`  | Создать новый контейнер без его автоматического запуска                     |
| `docker diff`    | Посмотреть изменения файлов в файловой системе контейнера                   |
| `docker events`  | Получать события от сервера Docker в реальном времени                       |
| `docker export`  | Экспортировать файловую систему контейнера в виде tar-архива                |
| `docker history` | Показать историю слоев выбранного образа                                    |
| `docker import`  | Создать образ из содержимого tar-архива                                     |
| `docker inspect` | Получить подробную низкоуровневую информацию об объектах Docker             |
| `docker kill`    | Принудительно остановить один или несколько запущенных контейнеров          |
| `docker load`    | Загрузить образ из tar-архива или стандартного ввода (STDIN)                |
| `docker logs`    | Получить логи (вывод консоли) конкретного контейнера                        |
| `docker pause`   | Приостановить все процессы внутри одного или нескольких контейнеров         |
| `docker port`    | Показать сопоставление портов хоста и контейнера                            |
| `docker rename`  | Переименовать существующий контейнер                                        |
| `docker restart` | Перезапустить один или несколько контейнеров                                |
| `docker rm`      | Удалить один или несколько контейнеров                                      |
| `docker rmi`     | Удалить один или несколько образов                                          |
| `docker save`    | Сохранить один или несколько образов в tar-архив                            |
| `docker start`   | Запустить один или несколько остановленных контейнеров                      |
| `docker stats`   | Отображать нагрузку на систему (ЦП, ОЗУ) контейнерами в реальном времени    |
| `docker stop`    | Плавно остановить один или несколько запущенных контейнеров                 |
| `docker tag`     | Создать тег (ссылку) для существующего образа                               |
| `docker top`     | Показать запущенные процессы внутри контейнера                              |
| `docker unpause` | Возобновить приостановленные процессы внутри контейнеров                    |
| `docker update`  | Обновить конфигурацию (лимиты ресурсов) одного или нескольких контейнеров   |
| `docker wait`    | Заблокировать терминал до остановки контейнера и вывести код его завершения |

### Глобальные параметры (Флаги)

Эти флаги можно добавлять к любым командам Docker:

- `--config string` — Путь к конфигурационным файлам клиента (по умолчанию используется `/home/grish/snap/docker/3505/.docker`).
- `-c, --context string` — Имя контекста для подключения к демону (переопределяет переменную `DOCKER_HOST`).
- `-D, --debug` — Включить режим отладки (детализированный вывод).
- `-H, --host string` — Указать адрес сокета демона Docker, к которому нужно подключиться.
- `-l, --log-level string` — Установить уровень логирования (`debug`, `info`, `warn`, `error`, `fatal`).
- `--tls` — Использовать шифрование TLS (подразумевается при использовании `--tlsverify`).
- `--tlscacert string` — Доверять сертификатам, подписанным только этим CA.
- `--tlscert string` — Путь к файлу TLS-сертификата.
- `--tlskey string` — Путь к файлу ключа TLS.
- `--tlsverify` — Использовать TLS и проверять удаленный сервер.
- `-v, --version` — Напечатать информацию о версии и выйти.

## Источники

[^1]: https://docs.docker.com/engine/install/ubuntu/
[^2]: https://docs.docker.com/desktop/setup/install/linux/ubuntu/
[^3]: https://dockerhosting.ru/blog/ustanovka-docker-v-astra-linux/
