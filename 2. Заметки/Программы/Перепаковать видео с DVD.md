# Перепаковать видео с DVD

На DVD видео всегда хранится в разрешении **720x576** (для стандарта PAL), что физически соответствует пропорциям 5:4. Но в самом файле прописывается специальный флаг (флаг соотношения сторон — DAR).

Старые рекордеры записывали видео полукадрами (чересстрочная развертка) для старых ЭЛТ-телевизоров. На современных прогрессивных мониторах и смартфонах это выглядит как горизонтальные полосы в движении.

## Склеить видео
### [Ubuntu](../Операционные%20системы/Linux/Ubuntu.md)

```sh
sudo apt update && sudo apt install ffmpeg

# VOB
## mkv
ffmpeg -i "concat:VTS_01_1.VOB|VTS_01_2.VOB|VTS_01_3.VOB|VTS_01_4.VOB" -vf "yadif=1:-1:0,setdar=5/3" -c:v libx264 -crf 19 -preset slow -c:a copy -c:s copy "input.mkv"
## mp4
ffmpeg -i "concat:VTS_01_1.VOB|VTS_01_2.VOB|VTS_01_3.VOB|VTS_01_4.VOB" -vf "yadif=1:-1:0,setdar=5/3" -c:v libx264 -crf 19 -preset slow -c:a aac -c:s copy -b:a 192k "input.mp4"

# MOD
ffmpeg -i "concat:MOV001.MOD|MOV002.MOD|MOV003.MOD|MOV004.MOD|MOV005.MOD|MOV006.MOD|MOV007.MOD" -vf "yadif=1,setdar=5/3" -c:v libx264 -crf 19 -preset slow -c:a copy -c:s copy input.mkv
```

## Найти границу перехода между сценами

```sh
ffmpeg -i "VTS_08_1.VOB" -vf "scdet=threshold=10" -an -f null -

# сохранить кусок отдельно (без перепаковки)
ffmpeg -ss 00:00:00 -i "VTS_03_1.VOB" -to 00:05:30.680 -c copy "VTS_03_2.VOB"
ffmpeg -ss 00:05:30.680 -i "VTS_03_1.VOB" -to 00:08:46.960 -c copy "VTS_03_3.VOB"
# сохранить кусок отдельно (с перепаковкой)
ffmpeg -i "VTS_03_1.VOB" -vf "yadif=1:-1:0,setdar=5/3" -c:v libx264 -crf 19 -preset slow -c:a copy -c:s copy "tmp.mkv"

# узнать время конца видео
ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 -sexagesimal "VTS_03_1.VOB"
ffprobe -v error -select_streams v:0 -show_entries stream=duration -of default=noprint_wrappers=1:nokey=1 -sexagesimal "VTS_03_1.VOB"
```


```sh
ffmpeg -i "concat:VTS_08_2.VOB|VTS_09_1.VOB|VTS_10_1.VOB" -vf "yadif=1:-1:0,setdar=5/3" -c:v libx264 -crf 19 -preset slow -c:a copy "tmp.mkv"

ffmpeg -i "VTS_03_1.VOB" -vf "scdet=threshold=5" -an -f null -
ffmpeg -ss 00:00:00 -i "VTS_03_1.VOB" -to 00:05:30.680 -c copy "VTS_03_2.VOB"
ffmpeg -ss 00:05:30.680 -i "VTS_03_1.VOB" -to 00:08:46.960 -c copy "VTS_03_3.VOB"
```

