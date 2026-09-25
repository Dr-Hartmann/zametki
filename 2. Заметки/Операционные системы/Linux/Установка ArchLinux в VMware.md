# Установка [ArchLinux](Linux/Arch.md) в VMware

## Подготовка виртуальной машины

- Скачать ISO: archlinux.org/download
- Создать VM в VMware (режим Typical):
    - Указать скачанный ISO.
    - Гостевая ОС: `Linux -> Other Linux 5.x or later kernel 64-bit` (или Linux 6.x, если доступно).
    - Настройка железа (Customize Hardware): ОЗУ >= 4 ГБ, CPU >= 2 ядра.
    - Сетевой адаптер: NAT (наиболее стабилен для VM, мост — по желанию).
- Включение UEFI (Важно): До запуска машины зайти в `VM -> Settings -> Options -> Advanced` и переключить Firmware на UEFI.

## Предварительная настройка (в Live-режиме)

- Проверка режима загрузки (должен быть UEFI)

```sh
cat /sys/firmware/efi/fw_platform_size   # Выведет 64
```

- Сеть и время

```sh
ping -c 3 ya.ru
timedatectl
ip link
```

- Увеличение шрифта консоли (опционально)

```sh
setfont            # базовый шрифт
setfont ter-v18b   # базовый, но побольше
```

- Настройка Pacman

```sh
nano /etc/pacman.conf

Color                   # включает цветной вывод в терминале
CheckSpace              # проверяет наличие места на диске перед установкой пакетов
ParallelDownloads = 15  # позволяет загружать пакеты одновременно

...

[multilib]
Include = /etc/pacman.d/mirrorlist
```

## Автоустановка

```sh
archinstall
```

#TODO

```
пример конфига
```

## Ручное управление разделами

- Настройка разделов диска

```sh
# проверить диски
lsblk      # список дисков
fdisk -l   # список с подробностями

cfdisk /dev/sda
# выбрать GPT для всех новых систем и UEFI
# MBR для старых устройств и в режиме BIOS
```

Схема разметки:

1. `/dev/sda1` — 1 GB — тип `EFI System`
2. `/dev/sda2` — 20 GB — тип `Linux root (x86-64) / Linux filesystem`
3. `/dev/sda3` — Всё оставшееся место — тип `Linux home`
4. `/dev/sda4` — 4 GB — тип `Linux swap` (Опционально)

После определения разделов: Write -> Quit.

- Форматирование и монтирование

```sh
# форматирование
mkfs.fat -F32 /dev/sda1   # /boot при условии, что не существует
mkfs.btrfs /dev/sda2       # /
mkfs.btrfs /dev/sda3       # /home
mkswap /dev/sda4          # /swap 

# монтирование
mount /dev/sda2 /mnt                # монтирование /
mount --mkdir /dev/sda1 /mnt/boot   # /boot
mount --mkdir /dev/sda3 /mnt/home   # /home
swapon /dev/sda4                    # /swap
```

- Установка базовой системы и пакетов

```sh
pacstrap -K /mnt base base-devel linux linux-firmware linux-headers nano vim networkmanager sudo bash-completion
```

- Настройка системы (Chroot)

```sh
genfstab -U /mnt >> /mnt/etc/fstab && arch-chroot /mnt
```

- Часовой пояс и локализация

```sh
ln -sf /usr/share/zoneinfo/Europe/Moscow /etc/localtime
hwclock --systohc

sed -i '/#en_US.UTF-8 UTF-8/s/^#//' /etc/locale.gen
sed -i '/#ru_RU.UTF-8 UTF-8/s/^#//' /etc/locale.gen

# nano /etc/locale.gen
# en_US.UTF-8 UTF-8
# ru_RU.UTF-8 UTF-8
# Ctrl+O, Enter, Ctrl+X

locale-gen

# Установка русского языка по умолчанию для интерфейса
echo "LANG=ru_RU.UTF-8" > /etc/locale.conf
```

- Сеть и Хостнейм

```sh
echo arch-vm > /etc/hostname && nano /etc/hosts

# 127.0.0.1 localhost
# ::1 localhost
# 127.0.1.1 arch-vm.localdomain arch-vm

# автозапуск сети
systemctl enable NetworkManager 
```

- Создание пользователей и паролей

```sh
# Пароль суперпользователя (root): 12345
passwd
# Создание обычного пользователя (например, user)
useradd -m -g users -G wheel -s /bin/bash grish && passwd grish
# sed -i '/# %wheel ALL=(ALL:ALL) ALL/s/^# //' /etc/sudoers
```

- Настройка sudo

```sh
EDITOR=nano visudo

# раскомментировать
###
%wheel ALL=(ALL:ALL) ALL
###
```

- Установка загрузчика

```sh
pacman -Syu --noconfirm konsole grub efibootmgr && grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB --removable && grub-mkconfig -o /boot/grub/grub.cfg
```

## Завершение установки

```sh
exit
umount -R /mnt
shutdown now
# вынуть установочный носитель
```

## Источники

[^1]: https://wiki.archlinux.org/title/Installation_guide
