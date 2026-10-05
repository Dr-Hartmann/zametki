# GitFlic развернуть локально

## Docker compose

1. Установить [Docker](../../../../Контейнеры/Docker.md)
2. Создайте сертификат для ssh сервера и ключевую пару RSA ключей

```sh
# Генерируем SSH-ключ сервера
ssh-keygen -t ed25519 -N "" -q -f ./key.pem

# Генерируем RSA-пару (нужен OpenSSL, он обычно идет в комплекте с Git for Windows)
# Если команда openssl не найдена, установите Git for Windows
openssl genpkey -algorithm RSA -out ./private_key.pem -pkeyopt rsa_keygen_bits:2048
openssl rsa -pubout -in private_key.pem -out ./public_key.pem
```

3. Копируем файлы во внутреннюю папку тома через временный контейнер-посредник (нужен Linux или Git Bash)

```shell
MSYS_NO_PATHCONV=1 docker run --rm -v gitflic_cert:/gitflic_cert -v "$(pwd):/_data" alpine:3.22 cp /_data/key.pem /_data/private_key.pem /_data/public_key.pem /gitflic_cert/
```

4. `docker compose up -d`

## Если хост - это другая машина

Если хост - отдельный ПК, то в маршрутизаторе необходимо установить статический IP-адрес для MAC-адреса хоста, желательно из диапазона, который не закреплён за DHCP, если не сказано иначе:

```sh
getmac /v  # узнать MAC-адрес (физический) хост-машины
## отключить DHCP для хост-машины
ipconfig /release # удалить IP-адрес с хост-машины
ipconfig /renew # запросить новый IP-адрес
```

Для подключения с другого устройства нужно удостовериться, что сеть безопасна, а в настройках этой сети стоит параметр **Частная**. Если это не сработало, необходимо:

1. Отключить брандмауэр (не безопасно)
2. Создать правило "Для входящих подключений" -- "Для порта" -- "TCP" -- "8088, 2255" -- "Разрешить подключение" -- "Частный профиль"

## Запушить в репозиторий

Создать своего пользователя или от админа (не рекомендуется).

```sh
git remote remove origin
git remote add origin http://<ip-адрес-хоста>:8080/path/to/<repo>.git
# ssh://git@<ip-адрес-хоста>:2255/path/to/<repo>.git
git push -u origin main
# git push --set-upstream origin main
```

## Если входишь как админ

- Почта: `adminuser@admin.local`
- Пароль: `qwerty123`

## Источники

[^1]: [Git](../Git.md)
