# Установка ArchLinux в VMware

## Подготовка виртуальной машины

- Скачать ISO: archlinux.org/download
- Создать VM в VMware (режим Typical):
    - Указать скачанный ISO.
    - Гостевая ОС: `Linux -> Other Linux 5.x or later kernel 64-bit` (или Linux 6.x, если доступно).
    - Настройка железа (Customize Hardware): ОЗУ >= 4 ГБ, CPU >= 2 ядра.
    - Сетевой адаптер: NAT (наиболее стабилен для VM, мост — по желанию).
- Включение UEFI (Важно): До запуска машины зайти в `VM -> Settings -> Options -> Advanced` и переключить Firmware на UEFI.

## Предварительная настройка (в Live-режиме)

### 1. Проверка режима загрузки (должен быть UEFI)

```sh
cat /sys/firmware/efi/fw_platform_size   # Выведет 64
```

### 2. Сеть и время

```sh
ping -c 3 ya.ru
timedatectl
ip link
```

### 3. Увеличение шрифта консоли (опционально)

```sh
setfont            # базовый шрифт
setfont ter-v18b   # базовый, но побольше
```

### 4. Настройка Pacman

```sh
nano /etc/pacman.conf

Color                   # включает цветной вывод в терминале
CheckSpace              # проверяет наличие места на диске перед установкой пакетов
ParallelDownloads = 10  # позволяет загружать пакеты одновременно

...

[multilib]
Include = /etc/pacman.d/mirrorlist
```

## Автоустановка

```sh
archinstall
```

## Ручное управление разделами

### 1. Настройка разделов диска

```sh
# проверить диски
lsblk      # список дисков
fdisk -l   # список с подробностями

cfdisk /dev/sda   # выбрать GPT для всех новых систем и UEFI
# MBR для старых устройств и в режиме BIOS
```

Схема разметки:

1. `/dev/sda1` — 1 GB — тип `EFI System`
2. `/dev/sda2` — 20 GB — тип `Linux root (x86-64) / Linux filesystem`
3. `/dev/sda3` — Всё оставшееся место — тип `Linux home`
4. `/dev/sda4` — 4 GB — тип `Linux swap` (Опционально)

После определения разделов: Write -> Quit.

### 2. Форматирование и монтирование

```sh
# форматирование
mkfs.fat -F32 /dev/sda1   # /boot при условии, что не существует
mkfs.ext4 /dev/sda2       # /
mkfs.ext4 /dev/sda3       # /home
mkswap /dev/sda4          # /swap 

# монтирование
mount /dev/sda2 /mnt                # монтирование /
mount --mkdir /dev/sda1 /mnt/boot   # /boot
mount --mkdir /dev/sda3 /mnt/home   # /home
swapon /dev/sda4                    # /swap
```

### 3. Установка базовой системы и пакетов

```sh
pacstrap -K /mnt base base-devel linux linux-firmware linux-headers nano vim networkmanager sudo bash-completion
```

### 4. Настройка системы (Chroot)

```sh
genfstab -U /mnt >> /mnt/etc/fstab && arch-chroot /mnt
```

### 5. Часовой пояс и локализация

```sh
ln -sf /usr/share/zoneinfo/Europe/Moscow /etc/localtime
hwclock --systohc

nano /etc/locale.gen
# раскомменитировать "en_US.UTF-8 UTF-8" и "ru_RU.UTF-8 UTF-8"
# Ctrl+O, Enter, Ctrl+X

# sed -i '/#en_US.UTF-8 UTF-8/s/^#//' /etc/locale.gen
# sed -i '/#ru_RU.UTF-8 UTF-8/s/^#//' /etc/locale.gen

locale-gen

# Установка русского языка по умолчанию для интерфейса
echo "LANG=ru_RU.UTF-8" > /etc/locale.conf

# Настройка шрифта и раскладки клавиатуры в виртуальной консоли (TTY)
echo "KEYMAP=us" > /etc/vconsole.conf
echo "FONT=cyr-sun16" >> /etc/vconsole.conf

# Настройка системной раскладки (Eng/Rus) с переключением по Ctrl+Shift для графической среды (X11/KDE/SDDM)
mkdir -p /etc/X11/xorg.conf.d
echo -e 'Section "InputClass"\n\tIdentifier "system-keyboard"\n\tMatchIsKeyboard "on"\n\tOption "XkbLayout" "us,ru"\n\tOption "XkbToggle" "grp:ctrl_shift_toggle"\nEndSection' > /etc/X11/xorg.conf.d/00-keyboard.conf
```

### 6. Сеть и Хостнейм

```sh
echo arch-vm > /etc/hostname && nano /etc/hosts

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
useradd -m -g users -G wheel -s /bin/bash grish && passwd grish
# sed -i '/# %wheel ALL=(ALL:ALL) ALL/s/^# //' /etc/sudoers
```

### 8. Настройка sudo

```sh
#TODO
EDITOR=nano visudo

%wheel ALL=(ALL:ALL) ALL # раскомментировать
```

### 9. Установка загрузчика

```sh
pacman -Syu --noconfirm konsole grub efibootmgr && grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB --removable && grub-mkconfig -o /boot/grub/grub.cfg
```

### 10. Установка графической оболочки

```sh
pacman -S --noconfirm xorg-server xorg-apps

pacman -S nvidia nvidia-utils   # драйверы NVIDIA
pacman -S xf86-video-ati        # драйверы AMD/ATI
pacman -S xf86-video-intel      # драйверы Intel

# GNOME
pacman -S --noconfirm gnome gdm && systemctl enable gdm

# KDE
pacman -S --noconfirm plasma sddm kde-system-meta && systemctl enable sddm

# Ctrl + Alt + F3

# sudo systemctl stop gdm && sudo systemctl disable gdm
# sudo systemctl stop sddm && sudo systemctl disable sddm

# sudo pacman -Rns gnome gdm
# sudo pacman -Rns plasma sddm kde-system-meta konsole

# sudo + скаичвание другого окружения ...

# sudo systemctl enable gdm
# sudo systemctl enable sddm

# reboot
```

### 11. Звук, Программы и VMware Tools

Чтобы внутри виртуальной машины работал общий буфер обмена с хостом, корректно менялось разрешение экрана и работал Drag&Drop, необходимо установить гостевые утилиты.

```sh
pacman -S --noconfirm pipewire pipewire-pulse pipewire-alsa wireplumber
pacman -S --noconfirm git wget firefox telegram obsidian steam...
pacman -S --noconfirm open-vm-tools gtk3 && systemctl enable vmtoolsd
```

## Завершение установки

```sh
exit
umount -R /mnt
reboot
```

## Источники

[^1]: https://wiki.archlinux.org/title/Installation_guide
