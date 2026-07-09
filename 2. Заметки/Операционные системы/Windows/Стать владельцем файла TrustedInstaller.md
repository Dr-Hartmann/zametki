# Стать владельцем файла TrustedInstaller

```shell
takeown /f "D:\WindowsApps"
icacls "D:\WindowsApps" /grant Администраторы:F
```

Для папки и вложенных файлов и папок:

```shell
takeown /f "путь_к_папке" /r /d y
icacls "путь_к_папке" /grant Администраторы:F /t
```

## Источники

[^1]: [Windows](Windows.md)
[^2]: https://remontka.pro/trustedinstaller/
