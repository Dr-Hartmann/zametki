# Discover

## [Arch](../Операционные%20системы/Linux/Arch.md)

Утилита для графического управления пакетами [pacman](../Операционные%20системы/Linux/Пакетный%20менеджер%20Pacman.md).

```sh
# ???
sudo pacman -Syu packagekit-qt6
sudo rm -f /var/lib/pacman/db.lck
sudo pacman -Sy archlinux-keyring && sudo pacman -Syu

flatpak repair --user
flatpak repair --system

# ???
sudo systemctl stop packagekit
sudo rm -f /var/lib/pacman/db.lck
sudo systemctl start packagekit
```
