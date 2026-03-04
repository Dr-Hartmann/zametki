# SSH-ключ

## Для себя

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

> **Примечание**: если имя пользователя в пути каталогов на русском языке, то нужно либо переименоваться, либо использовать команду в терминале с поддержкой кириллицы. Windows CMD.

5. Скопировать публичный ключ:

```bash
clip < ~/.ssh/id_ed25519.pub
```

6. Добавить ключ по пути: **GitHub** → **Settings** → **SSH and GPG keys** → **New SSH key** → вставить скопированный ключ → **Add SSH key**.
7. Проверить соединение:

```bash
ssh -T git@github.com
```

## Для GitHub Actions

1. Чтобы сгенерировать ключи специально для GitHub Actions, используйте следующую команду в терминале (на Linux, macOS или в Git Bash на Windows):

```bash
ssh-keygen -t ed25519 -C "github-actions-deploy" -f ~/.ssh/github_deploy_key
```

2. Когда спросят пароль, просто нажмите Enter (оставьте пустым). Для автоматического деплоя через GitHub Actions ключ должен быть без пароля, иначе скрипт «зависнет», ожидая ввода.
3. Для GitHub: Скопируйте содержимое приватного ключа:

```bash
cat ~/.ssh/github_deploy_key
```

Вставьте его под именем SSH_PRIVATE_KEY.

4. Для сервера: Скопируйте содержимое публичного ключа:

```bash
cat ~/.ssh/github_deploy_key.pub
```

Добавьте эту строку в файл `~/.ssh/authorized_keys` на вашем **сервере**.

## Источники

[^1]: [[Git]]
