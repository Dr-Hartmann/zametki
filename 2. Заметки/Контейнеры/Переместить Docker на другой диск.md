# Переместить Docker на другой диск

## Windows

```sh
# выключаем wsl
wsl --shutdown
# экспортируем данные docker-desktop
wsl --export docker-desktop D:\docker-desktop.tar
# убираем регистрацию данных docker-desktop
wsl --unregister docker-desktop
# импортируем данные docker-desktop в новую директорию
wsl --import docker-desktop D:\wslStore\ D:\docker-desktop.tar --version 2
# удалите D:\docker-desktop.tar
```
 
После этих манипуляций, все ваши истории с DockerDesktop будут располагаться в `D:\wslStore\`.

Но, это не означает, что данные (контейнеры, снимки и прочие) будут тоже находиться там. Для переноса именно данных Docker нужна дополнительная связка команд:

```shell
# выключаем wsl
wsl --shutdown
# экспортируем данные docker-desktop-data
wsl --export docker-desktop-data D:\docker-desktop-data.tar
# убираем регистрацию данных docker-desktop-data
wsl --unregister docker-desktop-data
# импортируем данные docker-desktop-data в новую директорию
wsl --import docker-desktop-data D:\Programs\Docker\ D:\docker-desktop-data.tar --version 2
# удалите D:\docker-desktop-data.tar
```

И вот только теперь именно под Windows ваш Docker будет храниться все свое барахло именно по пути D:\Programs\Docker\.
## Arch

```sh

```

## Ubuntu

Аналогично можно перенести и Ubuntu, и другие истории с wsl/Docker куда вам надо:

```bash
wsl --export Ubuntu ubuntu.tarwsl --unregister Ubuntuwsl --import Ubuntu D:\wslStore\Ubuntu\ ubuntu.tar --version 2
```

## Источники

[^1]: [Docker](Docker.md)
[^2]: [Перенос Docker на другой диск в Windows / Хабр](https://habr.com/ru/articles/766498/)
