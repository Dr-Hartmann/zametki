# Нарезать MKV на части по главам

## [Ubuntu](Ubuntu.md)

```sh
sudo apt install mkvtoolnix
```

## Нарезать MKV по главам

```sh
mkvmerge -i "input.mkv"
mkvmerge -J "input.mkv" | jq '.chapters'
mkvmerge -o "output.mkv" --split chapters:all "input.mkv"
mkvmerge -o "output.mkv" --split parts:00:05:30.680-0:08:46.960000 "VTS_03_1.VOB"
```

## Если есть VIDEO_TS.IFO и VIDEO_TS.BUP:

```sh
mkvmerge -o "output.mkv" --split "parts:$(./dvd-times.sh .)" "input.mkv"
```

Скрипт  `dvd-times.sh`:

```sh
#!/usr/bin/env bash
set -euo pipefail

DVD_DIR="${1:-.}"

# Получаем длительности из lsdvd
mapfile -t all_durations < <(
    lsdvd -Ox "$DVD_DIR" 2>/dev/null |
    sed -n 's/.*<length>\([0-9.]*\)<\/length>.*/\1/p'
)

# Проверяем, что была найдена хотя бы одна запись
if (( ${#all_durations[@]} == 0 )); then
    echo "Ошибка: записи в DVD директории не найдены" >&2
    exit 1
fi

# Отбрасываем служебные записи короче 2 секунд
durations=()

for duration in "${all_durations[@]}"; do
    if awk -v d="$duration" 'BEGIN { exit !(d >= 2) }'; then
        durations+=("$duration")
    fi
done

if (( ${#durations[@]} == 0 )); then
    echo "Ошибка: после фильтрации не осталось записей" >&2
    exit 1
fi

# Если вторая половина полностью повторяет первую, оставляем только первую половину.
if (( ${#durations[@]} % 2 == 0 )); then
    half=$(( ${#durations[@]} / 2 ))
    duplicate=true

    for ((i = 0; i < half; i++)); do
        if [[ "${durations[$i]}" != "${durations[$((i + half))]}" ]]; then
            duplicate=false
            break
        fi
    done

    if [[ "$duplicate" == true ]]; then
        durations=("${durations[@]:0:half}")
    fi
fi

# Перевод секунд в HH:MM:SS.mmm
format_time() {
    awk -v sec="$1" '
    BEGIN {
        h = int(sec / 3600)
        m = int((sec - h * 3600) / 60)
        s = sec - h * 3600 - m * 60

        printf "%02d:%02d:%06.3f", h, m, s
    }'
}

# Начальная точка
timestamps=("00:00:00.000")
total=0

# Вычисляем накопленные временные точки
for duration in "${durations[@]}"; do
    total=$(awk -v a="$total" -v b="$duration" \
        'BEGIN { printf "%.3f", a + b }')

    timestamps+=("$(format_time "$total")")
done

# Последняя точка — конец видео, а не начало следующей части.
unset 'timestamps[${#timestamps[@]}-1]'

parts=()

for ((i = 0; i < ${#timestamps[@]}; i++)); do
    start="${timestamps[$i]}"

    if (( i + 1 < ${#timestamps[@]} )); then
        end="${timestamps[$((i + 1))]}"
        parts+=("${start}-${end}")
    else
        parts+=("${start}-")
    fi
done

IFS=,
echo "${parts[*]}"
```
