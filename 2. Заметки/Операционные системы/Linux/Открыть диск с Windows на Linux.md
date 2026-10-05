# Открыть диск с [Windows](../Windows/Windows.md) на [Linux](Linux.md)

```sh
lsblk

# ???
sudo ntfsfix /dev/sdb1

# Флаг `-d` / `--clear-dirty` принудительно очищает статус "dirty bit" и удаляет лог незавершенной работы Windows
sudo ntfsfix -d /dev/sdb1
```
