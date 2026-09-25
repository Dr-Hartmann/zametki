# Сжать раздел и создать новый в [Linux](Linux/Linux.md)

## Этап 1. Сжатие Btrfs и создание нового раздела

```sh
# 1. Просмотр структуры дисков и точного имени целевого раздела
lsblk

# 2. Создание точки монтирования и монтирование корня Btrfs (subvolid=5)
sudo mkdir -p /tmp/source_root
sudo mount -o subvolid=5 /dev/nvme0n1p2 /tmp/source_root

# 3. Сжатие файловой системы Btrfs (например, уменьшаем до 50 Гигабайт)
sudo btrfs filesystem resize 50G /tmp/source_root

# 4. Изменение границ раздела в таблице разделов под новый размер FS
sudo parted /dev/nvme0n1 resizepart 2 50GB

# 5. Создание нового раздела btrfs на освободившемся месте (от 50 ГБ до конца диска)
sudo parted /dev/nvme0n1 mkpart primary btrfs 50GB 100%

# 6. Информирование ядра об изменениях таблицы разделов
sudo partprobe /dev/nvme0n1

# 7. Создание файловой системы ext4 на новом разделе
sudo mkfs.btrfs /dev/nvme0n1p3
```

## Этап 2. Перенос данных (`/home`) на новый раздел

```sh
# 1. Создание точки монтирования для нового раздела и его монтирование
sudo mkdir -p /tmp/new_home
sudo mount /dev/nvme0n1p3 /tmp/new_home

# 2. Проверка списка субтомов (убеждаемся в наличии @home)
sudo btrfs subvolume list /tmp/source_root

# 3. Побитовое копирование всех данных с сохранением прав доступа (атрибутов)
sudo cp -a /tmp/source_root/@home/. /tmp/new_home/

# 4. Сброс кэша записи на диск для гарантированного сохранения данных
sync

# 5. Демонтаж всех задействованных разделов
sudo umount /tmp/new_home
sudo umount /tmp/source_root
sudo umount -a

# далее в установщике смонтировать раздел без форматирования
```
