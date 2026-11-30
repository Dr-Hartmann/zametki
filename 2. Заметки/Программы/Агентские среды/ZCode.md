# ZCode

## [Ubuntu](../Операционные%20системы/Linux/Ubuntu/Ubuntu.md)

```sh
# установка
URL=$(curl -sL "https://zcode.z.ai/en" | grep -oE 'https://cdn-zcode\.z\.ai/zcode/electron/releases/[^"]+linux-x64\.deb' | head -n 1) && [ -n "$URL" ]
wget -O /tmp/zcode.deb "$URL"
sudo apt update && sudo apt install -y /tmp/zcode.deb
rm /tmp/zcode.deb

# удаление
sudo apt purge -y zcode
sudo apt autoremove -y
# (опционально) удаление пользовательских настроек, сессий и кэша
rm -rf ~/.config/ZCode ~/.config/zcode ~/.cache/ZCode ~/.cache/zcode ~/.zcode
```
