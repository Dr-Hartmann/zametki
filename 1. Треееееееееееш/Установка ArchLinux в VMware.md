# Установка ArchLinux в VMware

## Подготовка виртуальной машины

- **Скачать ISO**: archlinux.org/download
- **Создать VM в VMware** (режим _Typical_):
    - Указать скачанный ISO.
    - Гостевая ОС: `Linux -> Other Linux 5.x or later kernel 64-bit` (или Linux 6.x, если доступно).
    - Настройка железа (_Customize Hardware_): **ОЗУ** \(\ge \) 4 ГБ, **CPU** \(\ge \) 2 ядра.
    - Сетевой адаптер: **NAT** (наиболее стабилен для VM, мост — по желанию).
- **Включение UEFI (Важно)**: До запуска машины зайти в `VM -> Settings -> Options -> Advanced` и переключить Firmware на **UEFI**.

## Предварительная настройка (в Live-режиме)

### 1. Проверка режима загрузки (должен быть UEFI)

```sh
cat /sys/firmware/efi/fw_platform_size   # Выведет 64
ls /sys/firmware/efi/efivars             # выведет #TODO
```

### 2. Сеть и время

```sh
ping -c 3 ya.ru
timedatectl set-ntp true
ip link
```

### 3. Увеличение шрифта консоли (опционально)

```sh
setfont            # базовый шрифт
setfont ter-v18b   # базовый, но побольше
```

## Настройка Pacman

```sh
nano /etc/pacman.conf

Color                   # включает цветной вывод в терминале
CheckSpace              # проверяет наличие места на диске перед установкой пакетов
ParallelDownloads = 10  # позволяет загружать пакеты одновременно
```

## Автоустановка

```sh
archinstall
```


## Ручное управление разделами

### 1. Настройка разделов диска

```sh
cfdisk /dev/sda   # выбрать GPT для всех новых систем и UEFI
# MBR для старых устройств и в режиме BIOS
```

Схема разметки:

1. `/dev/sda1` — 1 GB — тип `EFI System`
2. `/dev/sda2` — 20 GB — тип `Linux root (x86-64)`
3. `/dev/sda3` — 4 GB — тип `Linux swap`
4. `/dev/sda4` — Всё оставшееся место — тип `Linux home`

После определения разделов: Write -> Quit.

```sh
lsblk       # список дисков
fdisk -l    # список с подробностями
```

### 2. Форматирование и монтирование

```sh
# форматирование
mkfs.fat -F32 /dev/sda1   # /boot при условии, что не существует
mkfs.ext4 /dev/sda2       # /
mkswap /dev/sda3          # /swap 
mkfs.ext4 /dev/sda4       # /home

# монтирование
mount /dev/sda2 /mnt                # монтирование /
mount --mkdir /dev/sda1 /mnt/boot   # /boot
mount --mkdir /dev/sda4 /mnt/home   # /home
swapon /dev/sda3                    # /swap

# проверить диски
lsblk      # список дисков
fdisk -l   # список с подробностями
```

### 3. Установка базовой системы и пакетов

```sh
pacstrap -K /mnt base base-devel linux linux-firmware linux-headers nano vim networkmanager sudo configuration
```

### 4. Настройка системы (Chroot)

```sh
genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot /mnt
```

### 5. Часовой пояс и локализация

```sh
ln -sf /usr/share/zoneinfo/Europe/Moscow /etc/localtime
hwclock --systohc --utc

nano /etc/locale.gen # раскомменитировать "en_US.UTF-8 UTF-8" и "ru_RU.UTF-8 UTF-8"
# Ctrl+O, Enter, Ctrl+X
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
```

### 6. Сеть и Хостнейм

```sh
echo arch-vm > /etc/hostname
nano /etc/hosts

# 127.0.0.1 localhost
# ::1 localhost
# 127.0.1.1 arch-vm.localdomain arch-vm

# автозапуск сети
systemctl enable NetworkManager 
```

### 7. Создание пользователей и паролей

```sh
# Пароль суперпользователя (root)
passwd   # 12345

# Создание обычного пользователя (например, user)
useradd -m -g users -G wheel -s /bin/bash user
passwd user
```

### 8. Настройка sudo

```sh
#TODO
EDITOR=nano visudo
%wheel ALL=(ALL:ALL) ALL
```

### 9. Установка загрузчика

```sh
pacman -S grub efibootmgr
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB --removable
grub-mkconfig -o /boot/grub/grub.cfg
```

### 10. Установка графической оболочки

```sh
pacman -S xorg-server xorg-apps xf86-video-vmware

pacman -S nvidia nvidia-utils   # драйверы NVIDIA
pacman -S xf86-video-ati        # драйверы AMD/ATI
pacman -S xf86-video-intel      # драйверы Intel

# GNOME
pacman -S gnome gdm
systemctl enable gdm  

# KDE
pacman -S plasma sddm kde-applications
systemctl enable sddm  
```

### 11. Звук, Программы и VMware Tools

Чтобы внутри виртуальной машины работал общий буфер обмена с хостом, корректно менялось разрешение экрана и работал Drag&Drop, необходимо установить гостевые утилиты.

```sh
pacman -S pipewire pipewire-pulse pipewire-alsa pipewire-jack wireplumber
pacman -S git wget firefox telegram obsidian ...

pacman -S open-vm-tools gtk3
systemctl enable vmtoolsd
systemctl enable vmblock-fuse
```

## Завершение установки

```sh
exit
umount -R /mnt
reboot
```

## Источники

[^1]: https://wiki.archlinux.org/title/Installation_guide
