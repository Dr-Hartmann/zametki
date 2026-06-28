# Steam

rm -rf ~/.local/share/Steam/ubuntu12_32/steam-runtime
rm -rf ~/.local/share/Steam/steamrt64
steam


cat ~/.local/share/Steam/logs/cef_log.txt | tail -n 20


sudo nano /usr/share/applications/steam.desktop

PrefersNonDefaultGPU=false


sudo update-desktop-database /usr/share/applications/
killall -9 steam steamwebhelper pressure-vessel 2>/dev/null




flatpak install -y flathub org.freedesktop.Platform.GL32.default/25.08 org.freedesktop.Platform.GL32.default/26.0.8 org.freedesktop.Platform.GL/default/25.08 org.freedesktop.Platform.codecs-extra/25.08-extra



killall -9 steam steamwebhelper pressure-vessel 2>/dev/null; gamescope -W 1920 -H 1080 -f -F fsr -- flatpak run com.valvesoftware.Steam


killall -9 steam steamwebhelper pressure-vessel 2>/dev/null; gamescope -W 1920 -H 1080 -f -F fsr -- steam

yay -S steam-native-runtime

flatpak permission-set background background com.valvesoftware.Steam yes $ flatpak run com.valvesoftware.Steam

flatpak run --command=steamcmd com.valvesoftware.Steam

## Источники

[^1]: 
