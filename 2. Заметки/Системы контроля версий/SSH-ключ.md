# SSH-ключ

- Проверить совпадает ли имя пользователя и почта на ПК и в профиле:

```bash
git config --global user.name
git config --global user.email
```

- При необходимости изменить на актуальные:

```bash
git config --global user.name "UserName"
git config --global user.email "name@email.com"
```

- Создать ключ по современным стандартам (пропустив все предложения):

```bash
ssh-keygen -t ed25519 -C "name@email.com"
```

- Из папки `C:\Users\name\.ssh` открыть терминал и выполнить (добавить идентификацию):

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

> **Примечание**: если имя пользователя в пути каталогов на русском языке, то нужно либо переименоваться, либо использовать команду в терминале с поддержкой кириллицы. Windows CMD.

- Скопировать публичный ключ:

```sh
# windows
clip < ~/.ssh/id_ed25519.pub
# linux
cat < ~/.ssh/id_ed25519.pub
```

- Добавить ключ по пути: **GitHub** → **Settings** → **SSH and GPG keys** → **New SSH key** → вставить скопированный ключ → **Add SSH key**.
- Проверить соединение:

```bash
ssh -T git@github.com
```

## Источники

[^1]: [Git](Git.md)
