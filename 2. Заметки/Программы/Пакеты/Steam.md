# Steam

## Установка

### [Arch](../../Операционные%20системы/Arch.md)

```sh
#TODO
mesa-2404
sudo pacman -S mesa

# Сначала убедитесь, что в `/etc/pacman.conf` раскомментирован репозиторий `[multilib]`, затем выполните
sudo pacman -S lib32-mesa
```

### [Ubuntu](../../Операционные%20системы/Ubuntu.md)

```sh
# как debian пакет
wget -O steam.deb "https://steampowered.com"
sudo apt install ./steam.deb -y
rm steam.deb

# как приложение через apt
sudo apt install steam
```
