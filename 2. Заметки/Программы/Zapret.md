# Zapret

## [Windows](../Операционные%20системы/Windows.md)

```sh
https://github.com/Flowseal/zapret-discord-youtube
```

## [Linux](../Операционные%20системы/Linux.md)

```sh
git clone https://github.com/Sergeydigl3/zapret-discord-youtube-linux.git
cd zapret-discord-youtube-linux

# Скачать рекомендованные версии (неинтерактивно)
./service.sh download-deps --default

./service.sh
# Интерактивный режим (запрос параметров)
./service.sh run

# Автозагрузка (системный сервис)
./service.sh service install
./service.sh service remove

# Создать ярлык в меню приложений (для GUI запуска)
./service.sh desktop install
# Удалить ярлык из меню приложений
./service.sh desktop remove

./service.sh service start
./service.sh service stop
./service.sh service restart

./service.sh config show
./service.sh config edit

./auto_tune_youtube.sh
```

## Источники

[^1]: https://github.com/Sergeydigl3/zapret-discord-youtube-linux
