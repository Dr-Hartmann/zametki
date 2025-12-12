
1. `pushd .` (Сохраните путь к старой папке в стеке)
2. `cd ..\..` (Перейдите в папку, которая вам нравится)
3. `popd`
4. `dism /online /export-driver /destination:C:\Drivers` (сохранить все драйверы)

активация Windows

```cmd
irm https://get.activated.win | iex
```

```powershell
iex (curl.exe -s --doh-url https://1.1.1.1/dns-query https://get.activated.win | Out-String)
```

## Источники

[^1]: [Windows commands | Microsoft Learn](https://learn.microsoft.com/ru-ru/windows-server/administration/windows-commands/windows-commands)
[^2]: [[Понятие терминала]]
