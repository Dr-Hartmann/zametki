# Cloudflare WARP

```sh
# запустить
sudo systemctl enable cloudflare-warp
sudo systemctl start cloudflare-warp
# остановить
sudo systemctl stop cloudflare-warp
sudo systemctl disable cloudflare-warp
```

## Arch

```sh
...
```

## Ubuntu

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
