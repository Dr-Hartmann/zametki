# GRUB

## [Linux](Linux/Linux.md)

```sh
sudo nano /etc/default/grub

###
GRUB_TIMEOUT_STYLE=hidden
GRUB_TIMEOUT=2
GRUB_RECORDFAIL_TIMEOUT=0
###

sudo update-grub
# cat /etc/default/grub
reboot
```
