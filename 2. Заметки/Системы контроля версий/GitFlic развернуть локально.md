# GitFlic развернуть локально

## Docker compose

1. Установить [[Docker]]

2. Создайте сертификат для ssh сервера и ключевую пару RSA ключей

```shell
# Генерируем SSH-ключ сервера
ssh-keygen -t ed25519 -N "" -q -f ./key.pem

# Генерируем RSA-пару (нужен OpenSSL, он обычно идет в комплекте с Git for Windows)
# Если команда openssl не найдена, установите Git for Windows
openssl genpkey -algorithm RSA -out ./private_key.pem -pkeyopt rsa_keygen_bits:2048
openssl rsa -pubout -in private_key.pem -out ./public_key.pem
```

3. Копируем файлы во внутреннюю папку тома через временный контейнер-посредник

```shell
MSYS_NO_PATHCONV=1 docker run --rm -v gitflic_cert:/gitflic_cert -v "$(pwd):/_data" alpine:3.22 cp /_data/key.pem /_data/private_key.pem /_data/public_key.pem /gitflic_cert/
```

4. `docker compose up -d`
5. Вход по 
- Почта: `adminuser@admin.local`
- Пароль: `qwerty123`

## Для подключения с другого устройства.

Для начала удостовериться, что сеть безопасна, а в настройках этой сети стоит параметр Частная. Если это не сработало, необходимо:

1. Отключить брандмауэр (не безопасно)
2. Создать правило "Для входящих подключений" -- "Для порта" -- "TCP" -- "8088, 2255" -- "Разрешить подключение" -- "Частный профиль"

- Узнать IP-адрес хост-машины: `ipconfig`
- Перейти по этому адресу.

## Запушить в репозиторий

Создать своего пользователя или от админа (не рекомендуется).

1. `git remote remove origin`
2. `git remote add origin http://<ip-адрес-хоста>:8088/path/to/<repo>.git` ИЛИ `ssh://git@<ip-адрес-хоста>:2255/path/to/<repo>.git`
3. `git push -u origin main` ИЛИ `git push --set-upstream origin main`
