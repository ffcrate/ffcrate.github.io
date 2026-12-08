# Eingefroren → FFCrate

Bibliothek · Benötigt einen Adapter

2.198 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/rrousselGit/freezed)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `@freezed, union, copyWith` | `Rust struct, enum, pattern matching` |
| `fromJson, toJson, unionKey` | DTO und Versionized Analysis |

## Funktion portieren

Vergleichen Sie Vereinigungsvarianten mit Rust enum, werten Sie Objekte mit struct. Definieren Sie Clone/PartialEq und das Serialisierungsschema getrennt von der Benutzeroberfläche.

### Records, Gewerkschaften und copyWith

Fehler- oder Aktionsoptionen enum, Gleichheitsfelder - explizite Rust-Typen. CopyWith ersetzen den gewünschten Strukturdatensatz.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Änderungen überprüfen**

Überprüfen Sie alle Zweige der alten if/map auf Armaturen.

### Serialisierung und Kompatibilität

Speichern Sie Drahtnamen, Enum-Werte und historische nullbare Felder. Geben Sie die Exportversion ein, wenn Sie das Schema ändern.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Änderungen überprüfen**

Dekodieren Sie die alte Nutzlast, die unbekannte Option und den fehlenden Wert.

## Ergebnis prüfen

Schauen Sie sich die Rundreise eines vorhandenen JSON, unbekannten Tags, der Nichtigkeit und der Abgleichstests an.

## Was FFCrate unterstützt

Der Dart-Generator und seine JSON-Konvention laufen nicht innerhalb von Cargo.

[FFCrate-Dokumentation](/de/guides/project-structure/) · [Primärquelle](https://pub.dev/packages/freezed)
