# Локальный crates.io

1. Создать репозиторий, в котором будут храниться все необходимые зависимости
2. `cargo add ...` для всего, что нужно.

```sh
mkdir crates.io # папка для хранения зависимостей (для удобства)
cd crates.io
```

3. Переместить файл `Cargo.toml` в целевую папку (при сохранении зависимостей все файлы будут там же, где и `Cargo.toml` с ними).

```sh
cargo install cargo-local-registry # утилита для сборки всех зависимостей проекта в локальную папку
cargo local-registry --sync ./registry # упаковать зависимости в файлы `.crate`
git add . && git commit -m "new pack"
git push
```

4. В своём проекте создать `.config/config.toml`

```sh
[source.crates-io]
replace-with = "gitflic-registry"

[source.gitflic-registry]
local-registry = "crates.io/crates.io" # или свой путь
```

5. В папке проекта открыть терминал и склонировать репозиторий с зависимостями как подмодуль

```sh
git submodule add http://<adress>:<port>/path/to/project.git cratesio
```

6. Сборка проекта: 

```sh
cargo run # может потребоваться --offline
```
