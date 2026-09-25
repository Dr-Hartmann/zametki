# Подключение к Wi-Fi через iwd (iwctl) в [Linux](Linux.md)

## Переход на systemd-networkd + iwd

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
