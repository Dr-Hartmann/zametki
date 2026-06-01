# Установка ArchLinuxв VMware

- скачать ISO: https://archlinux.org/download/
- создать новую виртуальную машину в VMware:
	- Typical
	- указать ISO
	- Linux, Other Linux 5.x or later kernel 64-bit
	- ввести имя виртуальной машины
	- Customize Hardware
		- ОЗУ лучше 4 ГБ
		- Processors минимум 2 ядра
		- Network Adapter в режиме NAT (Сетевой мост)
- выбрать "Arch Linux install medium (x86_64, UEFI)"
- нужно убедиться, что установка идёт в режиме UEFI:

```sh
cat /sys/firmware/efi/fw_platform_size
ls /sys/firmware/efi/efivars
```

если не работает, то нужно выключить виртуальную машину и в настойках "Advanced" (Расширенные) установить Прошивку->UEFI

- проверить соединение с Интернетом

```sh
ping -c 3 ya.ru
ip link
```

- текущий шрифт задаётся сокращенной командой:

```sh
setfont            # базовый шрифт
setfont ter-v18b   # базовый, но побольше
```

- установить системное время (важно):

```sh
timedatectl
timedatectl set-ntp true
```

- проверить диски:

```sh
lsblk       # список дисков
fdisk -l    # список с подробностями
```

## Автоустановка

```sh
archinstall
```

## Настройка pacman

```sh
nano /etc/pacman.conf

#UseSyslog              # отправляет логи pacman в системный журнал (отключено)
Color                   # включает цветной вывод в терминале
#NoProgressBar          # отключает отображение прогресс-бара при загрузке пакетов (отключено — прогресс-бар отображается)
CheckSpace              # проверяет наличие достаточного места на диске перед установкой пакетов
#VerbosePkgLists        # выводит подробный список пакетов при операциях (отключено — используется краткий вывод)
ParallelDownloads = 10  # позволяет загружать до 10 пакетов одновременно для ускорения установки
```

## Ручное управление разделами

- нарезать диски на разделы:

```sh
cfdisk /dev/sda   # выбрать GPT для всех новых систем и UEFI, MBR для старых устройств и в режиме BIOS
```

- sda1 (/boot)
	- 1G
	- EFI System
- sda2 (/, root)
	- 15-20G
	- Linux x86-64
- sda3 (/swap, раздел файлов подкачки)
	- 4G
	- Linux Swap
- sda4 (/home)
	- всё остальное
	- Linux Home

- после определения разделов: Write->Quit
- проверить диски:

```sh
lsblk       # список дисков
fdisk -l    # список с подробностями
```

- форматирование:

```sh
mkfs.fat -F32 /dev/sda1   # /boot при условии, что не существует
mkfs.ext4 /dev/sda2       # /
mkswap /dev/sda3          # /swap 
mkfs.ext4 /dev/sda4       # /home
```

- монтирование:

```sh
mount /dev/sda2 /mnt                # монтирование /
mount --mkdir /dev/sda1 /mnt/boot   # /boot
mount --mkdir /dev/sda4 /mnt/home   # /home
swapon /dev/sda3                    # /swap
```

- проверить диски:

```sh
lsblk       # список дисков
fdisk -l    # список с подробностями
```

- скачивание пакетов

```sh
pacstrap -K /mnt base linux linux-firmware nano vim
###
pacstrap -i /mnt base linux linux-firmware nano vim
###
pacstrap /mnt base base-devel linux linux-firmware linux-headers sudo nano networkmanager efibootmgr
```

- настройка окружения

```sh
genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot /mnt
```

- настройка времени

```sh
ln -sf /usr/share/zoneinfo/Europe/Moscow /etc/localtime
hwclock --systohc --utc
```

- настройка локали

```sh
nano /etc/locale.gen
# раскомменитировать "en_US.UTF-8 UTF-8" и "ru_RU.UTF-8 UTF-8"
# Ctrl+O, Enter, Ctrl+X
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
```

- настройка хоста и адреса

```sh
echo arch-hand-test > /etc/hostname
nano /etc/hosts
# 127.0.0.1 localhost
# ::1 localhost
# 127.0.1.1 arch-hand-test.localdomain arch-hand-test
```

- настройка сети

```sh
pacman -S networkmanager
systemctl enable NetworkManager 
```

- настройка пользователя

```sh
passwd
# 12345
```

- настройка загрузчика

```sh
pacman -S grub efibootmgr

mkdir /boot/efi
mount /dev/sda1 /boot/efi
lsblk                                  # для проверки всё ли норм смонтировано 

grub-install --target=x86_64-efi --bootloader-id=GRUB --efi-directory=/boot/efi --removable
grub-mkconfig -o /boot/grub/grub.cfg
```

- завершение

```sh
exit
umount -R /mnt
reboot
```

## Настройка sudo

```sh
#TODO
```

## Установка графической оболочки


```sh
pacman -S xorg-server xorg-apps
pacman -S nvidia nvidia-utils   # драйверы NVIDIA
pacman -S xf86-video-ati        # драйверы AMD/ATI
pacman -S xf86-video-intel      # драйверы Intel

# GNOME
pacman -S gnome gdm ttf-dejavu gnome-extra
sudo systemctl enable gdm  
reboot

# KDE
pacman -S plasma sddm sddm-kcm kde-applications
systemctl enable sddm  
reboot
```

## Установка звука

```sh
pacman -S pulseaudio
```

## Установка базовых программ

```sh
pacman -S git wget firefox telegram obsidian
```

## Установка VMware Tools

Чтобы внутри виртуальной машины работал общий буфер обмена с хостом, корректно менялось разрешение экрана и работал Drag&Drop, необходимо установить гостевые утилиты.

```sh
sudo pacman -S open-vm-tools xf86-video-vmware
sudo systemctl enable vmtoolsd
sudo systemctl start vmtoolsd
sudo systemctl enable vmblock-fuse
sudo systemctl start vmblock-fuse
```

Перезагрузите виртуальную машину. Теперь окно системы будет автоматически масштабироваться при изменении размеров окна VMware.

## Источники

[^1]: https://wiki.archlinux.org/title/Installation_guide
