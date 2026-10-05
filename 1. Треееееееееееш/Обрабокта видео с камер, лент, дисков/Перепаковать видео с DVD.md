# Перепаковать видео с DVD

На DVD видео всегда хранится в разрешении **720x576** (для стандарта PAL), что физически соответствует пропорциям 5:4. Но в самом файле прописывается специальный флаг (флаг соотношения сторон — DAR).

Старые рекордеры записывали видео полукадрами (чересстрочная развертка) для старых ЭЛТ-телевизоров. На современных прогрессивных мониторах и смартфонах это выглядит как горизонтальные полосы в движении.

### [Ubuntu](../../2.%20Заметки/Операционные%20системы/Linux/Ubuntu.md)

```sh
sudo apt update && sudo apt install ffmpeg
ffmpeg -encoders | grep nvenc  # Проверка поддержки NVIDIA
ffmpeg -encoders | grep vaapi  # Проверка поддержки Intel/AMD
```

## Склеить видео

```sh
# VOB
## mkv
ffmpeg -i "concat:VTS_01_1.VOB|VTS_01_2.VOB|VTS_01_3.VOB|VTS_01_4.VOB" -vf "yadif=1:-1:0,setdar=5/3" -c:v libx264 -crf 19 -preset slow -c:a copy -c:s copy "input.mkv"
## mp4
ffmpeg -i "concat:VTS_01_1.VOB|VTS_01_2.VOB|VTS_01_3.VOB|VTS_01_4.VOB" -vf "yadif=1:-1:0,setdar=5/3" -c:v libx264 -crf 19 -preset slow -c:a aac -c:s copy -b:a 192k "input.mp4"

# MOD
ffmpeg -i "concat:MOV001.MOD|MOV002.MOD|MOV003.MOD" -vf "yadif=1,setdar=5/3" -c:v libx264 -crf 19 -preset slow -c:a copy -c:s copy "input.mkv"
```

## Найти границу перехода между сценами

```sh
# найти резкие переходы между сценами
ffmpeg -i "VTS_08_1.VOB" -vf "scdet=threshold=10" -an -f null -

# сохранить кусок отдельно (без перепаковки)
ffmpeg -ss 00:00:00 -i "VTS_03_1.VOB" -to 00:05:30.680 -c copy "VTS_03_2.VOB"
ffmpeg -ss 00:05:30.680 -i "VTS_03_1.VOB" -to 00:08:46.960 -c copy "VTS_03_3.VOB"

# узнать время конца видео
## из метаданных
ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 -sexagesimal "VTS_03_1.VOB"
## подсчёт фактической длины
ffprobe -v error -select_streams v:0 -show_entries stream=duration -of default=noprint_wrappers=1:nokey=1 -sexagesimal "VTS_03_1.VOB"
```

## Аппаратное ускорение (не рекомендуется)

```sh
ffmpeg -i "concat:VTS_01_1.VOB|..." -vaapi_device /dev/dri/renderD128 -vf "yadif=1:-1:0,format=nv12,hwupload" -c:v h264_vaapi -bf 0 -rc_mode VBR -b:v 6M -maxrate 12M -qmin 10 -aspect 5:3 -c:a copy "/home/grish/Desktop/DVD2/tmp_gpu_vbr.mkv"
```

## Массово переименовать папки

```sh
cat > data-rename.sh <<'EOF'
...
EOF
###
#!/bin/bash

find . -mindepth 1 -maxdepth 1 -type d -print0 |
while IFS= read -r -d '' dir; do
    file=$(find "$dir" -type f \( \
        -iname '*.MOD' -o \
        -iname '*.MP4' -o \
        -iname '*.MTS' -o \
        -iname '*.MOV' -o \
        -iname '*.AVI' -o \
        -iname '*.MPG' -o \
        -iname '*.MPEG' \
    \) -print -quit)

    [ -z "$file" ] && continue

    date=$(stat -c '%y' "$file" | cut -d' ' -f1 | tr '-' '.')

    target="$date"
    n=2

    while [ -e "$target" ]; do
        target="${date}_${n}"
        ((n++))
    done

    mv -- "$dir" "$target"
done

###
chmod +x data-rename.sh
```

## Переименовать файлы с номерами в 16 системе в 10 систему (hex-декодирование)

```sh
cat > 16to10-rename.sh <<'EOF'
...
EOF
###

#!/bin/bash

for f in MOV*.{MOD,MOI}; do
    num="${f#MOV}"
    num="${num%.*}"
    dec=$((16#$num))
    ext="${f##*.}"

    new_name=$(printf 'MOV%03d.%s' "$dec" "$ext")

    if [[ "$f" != "$new_name" ]]; then
        printf '%s → %s\n' "$f" "$new_name"
        mv -- "$f" "$new_name"
    fi
done

###
chmod +x 16to10-rename.sh
```

## Рекурсивно переименовать файлы с номерами в 16 системе в 10 систему (hex-декодирование)

```sh
cat > 16to10-recursive-rename.sh <<'EOF'
...
EOF
###

#!/bin/bash

shopt -s globstar nullglob

declare -a files
declare -a new_names

# ============================================================
# 1. Собираем файлы и готовим план переименования
# ============================================================

for f in **/MOV*.{MOD,MOI}; do
    [[ -f "$f" ]] || continue

    dir=$(dirname -- "$f")
    base=$(basename -- "$f")
    ext="${base##*.}"

    num="${base#MOV}"
    num="${num%.*}"

    [[ "$num" =~ ^[0-9A-Fa-f]+$ ]] || continue

    dec=$((16#$num))

    new_base=$(printf 'MOV%03d.%s' "$dec" "$ext")
    new_name="${dir}/${new_base}"

    # Уже имеет правильное имя — ничего делать не нужно.
    [[ "$f" == "$new_name" ]] && continue

    files+=("$f")
    new_names+=("$new_name")
done

# ============================================================
# 2. Показываем план
# ============================================================

if ((${#files[@]} == 0)); then
    echo "Файлов для переименования нет."
    exit 0
fi

echo "План переименования:"
echo

for i in "${!files[@]}"; do
    printf '%s → %s\n' "${files[$i]}" "${new_names[$i]}"
done

echo
echo "Всего файлов: ${#files[@]}"
echo

read -r -p "Продолжить? [y/N] " answer

[[ "$answer" =~ ^[YyДд]$ ]] || {
    echo "Отменено."
    exit 0
}

# ============================================================
# 3. Проверяем конфликты конечных имён
# ============================================================

declare -A planned

for i in "${!files[@]}"; do
    new_name="${new_names[$i]}"

    # Два разных исходных файла хотят получить одно имя.
    if [[ -n "${planned[$new_name]+x}" ]]; then
        printf 'ОШИБКА: несколько файлов хотят получить имя:\n' >&2
        printf '  %s\n' "$new_name" >&2
        printf '  %s\n' "${planned[$new_name]}" >&2
        printf '  %s\n' "${files[$i]}" >&2
        exit 1
    fi

    planned["$new_name"]="${files[$i]}"
done

# ============================================================
# 4. Первый этап:
#    всем файлам выдаём уникальные временные имена
# ============================================================

declare -a temp_names

echo
echo "Этап 1: временные имена"
echo

for i in "${!files[@]}"; do
    f="${files[$i]}"
    dir=$(dirname -- "$f")
    base=$(basename -- "$f")
    ext="${base##*.}"

    # Уникальное временное имя.
    temp="${dir}/.rename_tmp_${BASHPID}_${i}.${ext}"

    while [[ -e "$temp" ]]; do
        temp="${dir}/.rename_tmp_${BASHPID}_${i}_$RANDOM.${ext}"
    done

    printf '%s → %s\n' "$f" "$temp"

    mv -- "$f" "$temp" || {
        echo "ОШИБКА при переименовании: $f" >&2
        exit 1
    }

    temp_names+=("$temp")
done

# ============================================================
# 5. Второй этап:
#    временные имена → конечные имена
# ============================================================

echo
echo "Этап 2: конечные имена"
echo

for i in "${!temp_names[@]}"; do
    temp="${temp_names[$i]}"
    new_name="${new_names[$i]}"

    printf '%s → %s\n' "$temp" "$new_name"

    mv -- "$temp" "$new_name" || {
        echo "ОШИБКА при переименовании: $temp" >&2
        exit 1
    }
done

echo
echo "Готово."

###
chmod +x 16to10-recursive-rename.sh
```

```sh
ffmpeg -i "concat:VTS_01_1.VOB|VTS_01_2.VOB|VTS_02_1.VOB|VTS_02_2.VOB|VTS_03_1.VOB|VTS_03_2.VOB|VTS_04_1.VOB" -vf "yadif=1:-1:0,setdar=5/3" -c:v libx264 -crf 19 -preset slow -c:a copy "/home/grish/Desktop/DVD2/tmp-4.mkv"

ffmpeg -i "VTS_03_1.VOB" -vf "scdet=threshold=5" -an -f null -
ffmpeg -ss 00:00:00 -i "VTS_04_1.VOB" -to 00:02:29.121 -c copy "VTS_04_2.VOB"
ffmpeg -ss 00:02:29.121 -i "VTS_04_1.VOB" -c copy "VTS_04_3.VOB"

mkvmerge -o "output.mkv" --split parts:00:00:00.000-00:32:46.080,00:32:46.080-01:03:45.680,01:03:45.680-01:41:10.560,01:41:10.560- "tmp.mkv"

mkvmerge -o "output.mkv" --split "parts:$(./dvd-times.sh .)" "input.mkv"
```
