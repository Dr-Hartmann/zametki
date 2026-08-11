# Mango HUD (Mangojuice, метрики игры)

Mangojuice

```sh
# Дает доступ к чтению датчиков системы (CPU/RAM) и видеокарте (GPU) для вывода статистики
sudo snap connect mangojuice:system-observe
sudo snap connect mangojuice:hardware-observe
```

- `Shift_R + F12` — включить / выключить оверлей.
- `Shift_R + F11` — сменить положение на экране.
- `Shift_L + F4` — перезагрузить файл настроек (применит изменения из MangoJuice прямо во время игры).

## [Arch](../Операционные%20системы/Arch.md)

```sh
...
```

## [Ubuntu](../Операционные%20системы/Ubuntu.md)

```sh
sudo apt update
snap install mangojuice
sudo apt install mangohud

# 
sudo apt remove mangohudctl mangojuice mangohud
```

## Источники

[^1]: https://flathub.org/en/apps/io.github.radiolamp.mangojuice
