# Docker

## Установка

### Arch

```sh
...
```

### Ubuntu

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

### Snap

sudo snap install docker

### sudo по умолчанию

# Добавляем текущего пользователя в группу docker
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker

# Проверяем права
docker ps

### Версии

sudo docker compose version
sudo docker version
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
sudo snap stop docker
sudo snap stop --disable docker
```

## Источники

[^1]: https://docs.docker.com/engine/install/ubuntu/
[^2]: https://dockerhosting.ru/blog/ustanovka-docker-v-astra-linux/
