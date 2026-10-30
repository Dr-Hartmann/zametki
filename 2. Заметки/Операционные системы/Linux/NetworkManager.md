# NetworkManager

#TODO 

[Linux](Linux.md)

## [Arch](Archlinux/Arch.md)

```sh
# Проверка доступности интерфейсов и установка пакета (если он был удален)
sudo pacman -S --needed networkmanager
```

## Включение NetworkManager

```sh
# Отключение служб systemd-networkd, их сокетов и iwd
sudo systemctl disable --now systemd-networkd.socket systemd-resolved.service systemd-resolved-monitor.socket systemd-resolved-varlink.socket systemd-networkd-varlink-metrics.socket systemd-networkd-resolve-hook.socket systemd-networkd-varlink.socket
sudo systemctl disable --now systemd-networkd systemd-resolved iwd

# Резервное копирование старых конфигураций systemd-networkd (если они есть)
sudo mkdir -p ~/network-backup
sudo mv /etc/systemd/network/* ~/network-backup/ 2>/dev/null

sudo systemctl enable --now NetworkManager
sudo systemctl status NetworkManager

# Удаление старого resolv.conf (NetworkManager создаст свой при старте)
sudo rm -f /etc/resolv.conf

sudo reboot

# Активация и запуск NetworkManager
sudo systemctl restart NetworkManager

# Проверка статуса и доступных сетей
nmcli device
nmcli radio wifi
```

## Диагностика Wi-Fi бэкенда (wpa_supplicant)

```sh
# Проверка статуса службы и запущенных процессов
sudo systemctl status wpa_supplicant
ps aux | grep wpa_supplicant

# Интерактивная проверка статуса интерфейса (замените wlan0 на ваш интерфейс из `ip link`)
ip link
sudo wpa_cli -i wlan0 status
sudo wpa_cli -p /run/wpa_supplicant -i wlan0 status
```

## Сетевые сертификаты

```sh
# проверка соединения
openssl s_client -connect ya.ru:443
curl -Iv https://ya.ru
ls -l /etc/ssl/certs/ca-certificates.crt

# проверка установки пакетов
sudo pacman -Syu --needed ca-certificates p11-kit

head -n 2 /etc/ssl/certs/ca-certificates.crt
openssl x509 -in /etc/ssl/certs/ca-certificates.crt -text -noout

pacman -Qi ca-certificates | sed -n '1,120p'
ls -l /etc/ssl/certs/
curl -V

# в конце верификация 0 ок
openssl s_client -connect ya.ru:443 -servername ya.ru -showcerts </dev/null

# исправление
sudo timedatectl set-ntp true
timedatectl status

# добавление DNS
echo "nameserver 1.1.1.1" | sudo tee /etc/resolv.conf
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf

sudo nano /etc/NetworkManager/NetworkManager.conf

# [main]
# dns=default
# [global-dns]
# servers=1.1.1.1;8.8.8.8;

sudo systemctl restart NetworkManager

# Обновите хранилище корневых сертификатов
sudo update-ca-certificates --fresh
sudo update-ca-trust extract
sudo trust extract-compat
# если не сработало и если есть куча сертификатов в папке, можно собрать один
ls -l /etc/ssl/certs/
cat /etc/ssl/certs/*.pem | sudo tee /etc/ssl/certs/ca-certificates.crt > /dev/null
```
