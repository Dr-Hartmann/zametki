# Telegram

## Arch

```sh
sudo pacman -S telegram-desktop
# прокси-приложение
git clone https://aur.archlinux.org/tg-ws-proxy-bin.git
cd tg-ws-proxy-bin
makepkg -si
```

## Ubuntu

```sh
sudo snap install telegram-desktop
# скачать прокси-приложение
sudo apt install ./TgWsProxy_linux_amd64.deb
```

Должна быть автонастройка и запуск.

## Источники

[^1]: https://github.com/Flowseal/tg-ws-proxy
[^2]: https://github.com/Flowseal/tg-ws-proxy/blob/main/docs/README.linux.md
