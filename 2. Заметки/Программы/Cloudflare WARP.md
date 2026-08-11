# Cloudflare WARP

```sh
# запустить
# note: добавляет warp-taskbar.service в автозапуск
sudo systemctl enable warp-svc
sudo systemctl start warp-svc

systemctl --user enable warp-taskbar.service

# остановить
systemctl --user list-unit-files | grep -i warp
systemctl --user list-units | grep -i warp

systemctl --user disable warp-taskbar.service
systemctl --user stop warp-taskbar.service
```

## Установка

### [Arch](../Операционные%20системы/Arch.md)

```sh
...
```

### [Ubuntu](../Операционные%20системы/Ubuntu.md)

```sh
# tустановка
# Add cloudflare gpg key
curl -fsSL https://pkg.cloudflareclient.com/pubkey.gpg | sudo gpg --yes --dearmor --output /usr/share/keyrings/cloudflare-warp-archive-keyring.gpg
# Add this repo to your apt repositories
echo "deb [signed-by=/usr/share/keyrings/cloudflare-warp-archive-keyring.gpg] https://pkg.cloudflareclient.com/ $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/cloudflare-client.list
# Install
sudo apt update && sudo apt install cloudflare-warp

# удаление
sudo apt purge cloudflare-warp -y && sudo apt autoremove -y
```

## Источники

[^1]: https://pkg.cloudflareclient.com/
[^2]: [Zapret](Zapret.md)
