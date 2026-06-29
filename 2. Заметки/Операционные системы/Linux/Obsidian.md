# Obsidian

## Ubuntu

```sh
# скачать *.AppImage from https://github.com/obsidianmd/obsidian-releases/releases

sudo add-apt-repository universe
sudo apt update
sudo apt install libfuse2t64

chmod +x Obsidian-*.AppImage
./Obsidian-*.AppImage --no-sandbox

nano ~/.local/share/applications/obsidian.desktop

###
[Desktop Entry]
Name=Obsidian
Exec=/home/ИМЯ_ПОЛЬЗОВАТЕЛЯ/PortableApps/Obsidian-*.AppImage --no-sandbox
Icon=obsidian
Type=Application
Categories=Office;TextEditor;
Terminal=false
###

chmod +x ~/.local/share/applications/obsidian.desktop
```


## Источники

[^1]: 
