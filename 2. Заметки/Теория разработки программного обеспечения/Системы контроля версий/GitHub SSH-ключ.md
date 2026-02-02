# GitHub SSH-ключ

1. Проверить совпадает ли имя пользователя и почта на ПК и в профиле:

```bash
git config --global user.namegit
git config --global user.email
```

2. При необходимости изменить на актуальные:

```bash
git config --global user.name "UserName"
git config --global user.email "name@email.com"
```

3. Создать ключ по современным стандартам (пропустив все предложения):

```bash
ssh-keygen -t ed25519 -C "name@email.com"
```

4. Из папки `C:\Users\name\.ssh` открыть терминал и выполнить (добавить идентификацию):

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

> **Примечание**: если имя пользователя на русском языке, то нужно либо переименоваться, либо использовать команду в терминале с поддержкой кириллицы. Windows CMD.

5. Скопировать публичный ключ:

```bash
clip < ~/.ssh/id_ed25519.pub
```

6. Добавить ключ по пути: **GitHub** → **Settings** → **SSH and GPG keys** → **New SSH key** → вставить скопированный ключ → **Add SSH key**.
7. Проверить соединение:

```bash
ssh -T git@github.com
```

## Источники

[^1]: [[GitHub]]
[^2]: [[Git]]
