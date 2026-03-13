# GitFlic развернуть локально

Установить [[Docker]]

1. Создать том для хранения сертификатов

```shell
docker volume create gitflic_cert
```

1. Создайте сертификат для ssh сервера и ключевую пару RSA ключей

```shell
# Генерируем SSH-ключ сервера
ssh-keygen -t ed25519 -N "" -q -f ./key.pem

# Генерируем RSA-пару (нужен OpenSSL, он обычно идет в комплекте с Git for Windows)
# Если команда openssl не найдена, установите Git for Windows
openssl genpkey -algorithm RSA -out ./private_key.pem -pkeyopt rsa_keygen_bits:2048
openssl rsa -pubout -in private_key.pem -out ./public_key.pem
```



3. ...

```shell
# Копируем файлы во внутреннюю папку тома через временный контейнер-посредник
docker run --rm -v gitflic_cert:/data -v "${PWD}:/host" alpine sh -c "cp /host/private_key.pem /host/public_key.pem /host/key.pem /data/"
```

```bash
docker run --rm -v gitflic_cert:/data -v "D:\gitflic-server_onpremise_4.8.0\docker:/host" alpine sh -c "ls -la /host && cp /host/*.pem /data/"
```

4. ...

```shell
docker run --rm -v gitflic_cert:/data alpine ls -l /data
```
