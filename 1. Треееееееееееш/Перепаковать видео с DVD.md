# Перепаковать видео с DVD

На DVD видео всегда хранится в разрешении **720x576** (для стандарта PAL), что физически соответствует пропорциям 5:4. Но в самом файле прописывается специальный флаг (флаг соотношения сторон — DAR). При простой перепаковке через `-c copy` этот флаг часто теряется, и плееры сжимают картинку до 4:3.

Старые рекордеры записывали видео полукадрами (чересстрочная развертка) для старых ЭЛТ-телевизоров. На современных прогрессивных мониторах и смартфонах это выглядит как горизонтальные полосы в движении.

```txt
file 'VTS_01_1.VOB'
...
```

## [Ubuntu](../2.%20Заметки/Операционные%20системы/Ubuntu.md)

```sh
sudo apt update && sudo apt install ffmpeg

### VOB
ffmpeg -i "concat:VTS_01_1.VOB|..." -vf "yadif=0:-1:0,setdar=16/9" -c:v libx264 -crf 19 -preset slow -c:a copy dvd.mkv
# или
ffmpeg -i "concat:VTS_01_1.VOB|..." -vf "yadif=0:-1:0,setdar=16/9" -c:v libx264 -crf 19 -preset slow -c:a aac -b:a 192k dvd.mp4
# или из списка echo file 'VTS_01_1.VOB' ... > list.txt
ffmpeg -f concat -safe 0 -i list.txt -vf "yadif=0:-1:0,setsar=16/9" -c:v libx264 -crf 19 -preset slow -c:a aac -b:a 192k -vsync cfr dvd.mkv

### MOD
ffmpeg -i "concat:MOV001.MOD|MOV002.MOD|MOV003.MOD|MOV004.MOD|MOV005.MOD|MOV006.MOD|MOV007.MOD" -vf "yadif=1,setdar=5/3"  -c:v libx264 -crf 19 -preset slow -c:a copy camera.mkv
```

Нарезать MKV

```sh
sudo apt update && sudo apt install mkvtoolnix
mkvmerge -o chapter.mkv --split chapters:all output_fixed.mkv
```