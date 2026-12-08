# Соберите релиз для компьютера

Соберите Night Signal с обложками и аудио, затем проверьте зависимости для целевой платформы.

[Проверка и обзор судна](/ru/guides/ship/index.md)

## Построить и запустить {#build}

```sh
cargo build --locked --offline --release -p ffcrate-night-signal --no-default-features --features desktop --bin night-signal
```

На macOS запустите `target/release/night-signal`, а на Windows — `target\release\night-signal.exe`. Без аргументов откроется готовое приложение. Обложки и аудио входят в исполняемый файл. При запуске пример извлекает их во временный каталог для системных медиа-API, а при штатном выходе удаляет этот каталог.

## Проверьте зависимости релиза {#graph}

```sh
cargo tree --locked --offline -p ffcrate-night-signal --no-default-features --features desktop -e normal,build
```

Обычные зависимости и зависимости сборки должны указывать на пакеты из рабочего пространства. Testkit нужен при разработке. Передайте `--target` для целевой машины. [Дерево зависимостей Cargo](https://doc.rust-lang.org/cargo/commands/cargo-tree.html)

## Подготовьте пакет к распространению {#package}

Сначала проверьте локальный бинарник. Затем задайте постоянный идентификатор пакета, выберите установщик или переносимый пакет и подпишите артефакт для распространения. На чистой машине проверьте установку, звук, выход и обновление. [Релизы и OTA](/ru/guides/delivery/) · [Упаковка](/ru/libraries/pack/)
