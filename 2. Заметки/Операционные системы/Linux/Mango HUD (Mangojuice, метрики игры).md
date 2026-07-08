# Mango HUD (Mangojuice, метрики игры)

Mangojuice

```sh
# Дает доступ к чтению датчиков системы (CPU/RAM)
sudo snap connect mangojuice:system-observe
# Дает доступ к видеокарте (GPU) для вывода статистики
sudo snap connect mangojuice:hardware-observe
```

- `Shift_R + F12` — включить / выключить оверлей.
- `Shift_R + F11` — сменить положение на экране.
- `Shift_L + F4` — перезагрузить файл настроек (применит изменения из MangoJuice прямо во время игры).

## Arch

```sh
...
```

## Ubuntu

```sh
sudo apt update
sudo apt install mangojuice mangohud
```


## Источники

[^1]: https://flathub.org/en/apps/io.github.radiolamp.mangojuice
