# fastfetch

## [Ubuntu](Ubuntu/Ubuntu.md)

```sh
sudo apt install fastfetch
fastfetch --gen-config
fastfetch
```

## Поменять иконку

```sh
nano ~/.config/fastfetch/config.jsonc
```

### kitty

```json
{
	"logo": {
        "type": "kitty",
        "source": "~/.config/fastfetch/logo.png",
        "width": 30,
        "height": 15
    },
}
```

### chafa

```sh
sudo apt install chafa
```

```json
{
	"logo": {
		"type": "chafa",
		"source": "~/.config/fastfetch/logo.png"
	},
}
```

## Сервисы перевода изображения в символы:

- Linux иконки: https://fastfetch.dev/logos/
- Своя иконка: https://www.prodesigner.app/ru/tools/ascii/ - Детально, 20px на символ (60 x 30)

## Параметры изображений

- `40 × 20` — ширина 40 символов, высота 20 строк.
- `30 × 15` — более компактный вариант.
- `20 × 10` — маленький логотип.

Оптимально где-то 50.