# Локальный crates.io

1. Создать репозиторий, в котором будут храниться все необходимые зависимости
2. `cargo add ...` для всего, что нужно.

```sh
mkdir crates.io # папка для хранения зависимостей (для удобства)
cd crates.io
```

3. Переместить файл `Cargo.toml` в целевую папку (при сохранении зависимостей все файлы будут там же, где и `Cargo.toml` с ними).

```rust
// корневой файл Cargo.toml
[workspace]
members = ["crates.io"]

// Cargo.toml в подпапке
[package]
name = "local-crates-io"
version = "0.1.0"
edition = "2024"

[dependencies]
serde = "1.0.228"
serde_json = "1.0.149"
tokio = { version = "1.50.0", features = ["full"] }
uuid = "1.23.0"
// и т.д.
```

4. Установить и использовать утилиту для сбора всех зависимостей проекта в локальную папку
```sh
cargo install cargo-local-registry
cargo local-registry --sync ./registry # упаковать зависимости в файлы `.crate`
git add . && git commit -m "new pack"
git push
```

5. В своём проекте создать `.config/config.toml`

```sh
[source.crates-io]
replace-with = "gitflic-registry"

[source.gitflic-registry]
local-registry = "crates.io/crates.io" # или свой путь
```

6. В папке проекта открыть терминал и склонировать репозиторий с зависимостями как подмодуль

```sh
git submodule add http://<adress>:<port>/path/to/project.git crates.io
# git submodule add http://localhost:18080/project/adminuser/local-crates-io.git crates.io
git submodule update --init --recursive --depth 1
```

7. Сборка проекта: 

```sh
cargo run # может потребоваться --offline
```
