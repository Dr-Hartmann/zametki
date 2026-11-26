# Локальный crates.io

- Создать [Git](../../Системы%20контроля%20версий/Git.md)-репозиторий [Rust](Rust.md) `local-crates-io`, в котором будут храниться все необходимые зависимости
- `cargo add ...` для всего, что нужно.

```sh
mkdir local-crates.io # папка для хранения зависимостей (для удобства)
```

- Переместить файл `Cargo.toml` в целевую папку (при сохранении зависимостей все файлы будут там же, где и `Cargo.toml` с ними), создать в корне файл с `workspace`:

```sh
// корневой файл Cargo.toml
[workspace]
members = ["local-crates.io"]

// Cargo.toml в подпапке
[package]
name = "local-crates-io"
version = "0.1.0"
edition = "2024"

[dependencies]
serde = "1.0.228"
tokio = "1.50.0"
uuid = "1.23.0"
// и т.д.
```

- Установить и использовать утилиту для сбора всех зависимостей проекта в локальную папку:

```sh
cargo install cargo-local-registry
rustup update stable
cargo update

cd local-crates.io
cargo local-registry --sync registry # упаковать зависимости в файлы `.crate`

git add . && git commit -m "new pack"
git push
```

- В своём проекте создать `.config/config.toml`

```sh
[source.crates-io]
registry = 'sparse+https://index.local-crates.io/'
replace-with = "rust-local-registry"

[source.rust-local-registry]
local-registry = "local-crates-io/local-crates.io"
```

- В папке своего проекта открыть терминал и склонировать репозиторий с зависимостями как подмодуль:

```sh
git submodule add --force https://gitflic.ru/project/diplomchgu2026/local-crates-io.git
git submodule add --force https://gitflic.ru/project/gitflic/documentation.git
```

- Обновить последние 10 коммитов в подмодуле с зависимостями:

```sh
# git submodule deinit -f .
# rm -rf .git/modules/
git submodule update --init --recursive --remote --depth 10
```

- Сборка своего проекта:

```sh
# может потребоваться --offline
cargo run
```
