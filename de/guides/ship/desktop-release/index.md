# Desktop-Release bauen

Baue Night Signal mit Covern und Audio und prüfe die Abhängigkeiten für dein Release-Ziel.

[Überprüfung und Schiffsübersicht](/de/guides/ship/index.md)

## Build und Launch {#build}

```sh
cargo build --locked --offline --release -p ffcrate-night-signal --no-default-features --features desktop --bin night-signal
```

Starte `target/release/night-signal` unter macOS oder `target\release\night-signal.exe` unter Windows. Ohne Argumente öffnet sich die fertige App. Die ausführbare Datei enthält Cover und Audio. Beim Start entpackt sie beides für die System-Medien-APIs in ein temporäres Verzeichnis. Beim regulären Beenden wird es entfernt.

## Release-Abhängigkeiten prüfen {#graph}

```sh
cargo tree --locked --offline -p ffcrate-night-signal --no-default-features --features desktop -e normal,build
```

Normale Abhängigkeiten und Build-Abhängigkeiten sollten alle aus dem Workspace stammen. Testkit ist eine Entwicklungsabhängigkeit. Gib mit `--target` das Installationsziel an. [Cargo-Abhängigkeitsgraphen](https://doc.rust-lang.org/cargo/commands/cargo-tree.html)

## Paket für die Auslieferung vorbereiten {#package}

Prüfe zuerst die lokale ausführbare Datei. Vergib dann eine feste Paketkennung, wähle Installer oder portables Paket und signiere das Artefakt für die Auslieferung. Teste auf einem sauberen System Installation, Wiedergabe, Beenden und Update. [Releases und OTA](/de/guides/delivery/) · [Verpackungen](/de/libraries/pack/)
