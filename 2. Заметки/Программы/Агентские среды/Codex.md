# Codex

- https://linuxcapable.com/how-to-install-codex-cli-on-ubuntu-linux/

## Установка

### [Linux](../../Операционные%20системы/Linux/Linux.md)

```sh
bwrap --unshare-user --ro-bind / / --proc /proc --dev /dev true
printf 'exit status: %s\n' "$?"
```

### [curl](../../Операционные%20системы/Linux/curl.md)

```sh
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

### [npm](../Пакеты/npm.md)

```sh
npm install -g @openai/codex
```

### [Ubuntu](../../Операционные%20системы/Linux/Ubuntu/Ubuntu.md)

```sh
sudo apt update && sudo apt upgrade
sudo apt install bubblewrap
sudo apt install curl ca-certificates
```
