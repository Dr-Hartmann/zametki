# Звук, Программы и VMware Tools

Чтобы внутри виртуальной машины работал общий буфер обмена с хостом, корректно менялось разрешение экрана и работал Drag&Drop, необходимо установить гостевые утилиты.

```sh
pacman -S --noconfirm pipewire pipewire-pulse pipewire-alsa wireplumber
pacman -S --noconfirm git wget firefox telegram obsidian steam...
pacman -S --noconfirm open-vm-tools gtk3 && systemctl enable vmtoolsd
```

## Источники

[^1]: 
