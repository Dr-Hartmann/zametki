# Mango

- https://flathub.org/en/apps/io.github.radiolamp.mangojuice

## [Ubuntu](../../Операционные%20системы/Linux/Ubuntu/Ubuntu.md)

- `Shift_R + F12` или `Shift_R + F1` — включить / выключить оверлей.
- `Shift_R + F11` — сменить положение на экране.
- `Shift_L + F4` — перезагрузить файл настроек (применит изменения из MangoJuice прямо во время игры).
```sh
sudo apt update

###
snap install mangojuice
# Дает доступ к чтению датчиков системы (CPU/RAM) и видеокарте (GPU) для вывода статистики
sudo snap connect mangojuice:system-observe
sudo snap connect mangojuice:hardware-observe

### ???
cd ~/Downloads && curl -s https://github.com | grep  "browser_download_url.*AppImage" | cut -d '"' -f 4 | xargs wget -q --show-progress
sudo mv ~/Downloads/MangoJuice*.AppImage /usr/local/bin/mangojuice
sudo chmod +x /usr/local/bin/mangojuice
sudo chmod -R +r /sys/class/powercap/intel-rapl/
###

sudo apt install mangohud

# ???
sudo apt remove mangohudctl mangojuice mangohud
```
