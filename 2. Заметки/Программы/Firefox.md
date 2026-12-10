# Firefox

- https://www.firefox.com/ru/download/all/desktop-release/linux64/ru/
- https://support.mozilla.org/ru/kb/ustanovka-firefox-na-linux#w_sistemnaia-ustanovka-firefox-dlia-opytnykh-polzovatelei

## [Linux](../Операционные%20системы/Linux/Linux.md)


```sh
# скачать tar.xz пакет
tar xJf firefox-*.tar.xz
rm firefox-*.tar.xz
sudo mv firefox /opt
sudo ln -s /opt/firefox/firefox /usr/local/bin/firefox
sudo wget https://raw.githubusercontent.com/mozilla/sumo-kb/main/install-firefox-linux/firefox.desktop -P /usr/local/share/applications
```
