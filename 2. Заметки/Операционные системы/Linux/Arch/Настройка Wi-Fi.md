# Настройка Wi-Fi

## Отключение NetworkManager (Переход на systemd-networkd + iwd)

```sh
# Проверка текущего сетевого соединения и интерфейсов
ping -c 3 ya.ru
ip link

# Восстановление ранее сохраненной конфигурации systemd-networkd
sudo mv ~/network-backup/* /etc/systemd/network/ 2>/dev/null

# Остановка и полное отключение NetworkManager
sudo systemctl disable --now NetworkManager NetworkManager-dispatcher NetworkManager-wait-online

# Очистка симлинка resolv.conf, созданного NetworkManager
sudo rm -f /etc/resolv.conf

# Включение и запуск стандартного стека Arch Linux
sudo systemctl enable --now systemd-networkd systemd-resolved iwd
```

## Подключение к Wi-Fi через iwd (iwctl)

```sh
# Запуск интерактивной оболочки iwctl
iwctl

# --- Команды внутри консоли iwctl ---
# 1. Вывести список беспроводных устройств (например, wlan0)
device list
# 2. Включить сканирование сетей для устройства wlan0
station wlan0 scan
# 3. Показать список найденных Wi-Fi сетей
station wlan0 get-networks
# 4. Подключиться к вашей сети (потребуется ввести пароль)
station wlan0 connect "Имя_Вашей_Сети"
# 5. Проверить статус подключения
station wlan0 show
# 6. Выйти из утилиты
exit
```

## Включение NetworkManager

```sh
# Проверка доступности интерфейсов и установка пакета (если он был удален)
sudo pacman -S --needed networkmanager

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


## Источники

[^1]: 