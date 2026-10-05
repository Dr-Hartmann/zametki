# SSH для GitHub Actions

1. Чтобы сгенерировать [[../SSH-ключ]] специально для GitHub Actions, используйте следующую команду в терминале (на Linux, macOS или в Git Bash на Windows):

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

Добавьте эту строку в файл `~/.ssh/authorized_keys` на вашем сервере.

## Источники

[^1]: [Git](../Git.md)
