# Discover

Утилита для графического управления пакетами [pacman](Pacman.md).

```sh
# ???
sudo pacman -Syu packagekit-qt6
sudo rm -f /var/lib/pacman/db.lck
sudo pacman -Sy archlinux-keyring && sudo pacman -Syu

# ???
sudo systemctl stop packagekit
sudo rm -f /var/lib/pacman/db.lck
sudo systemctl start packagekit
```

## [Flatpak](Flatpak.md)

```sh
# ???
flatpak repair --user
flatpak repair --system
```
