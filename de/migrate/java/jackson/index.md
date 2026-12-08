# Jackson FFCrate

Bibliothek · Benötigt einen Adapter

2378 GitHub · Jackson Core Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/FasterXML/jackson-core)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `ObjectMapper, @JsonProperty, @JsonTypeInfo` | Rust struct/enum und Codec |
| `@JsonIgnoreProperties, @JsonCreator, defaults` | prüfbar |

## Funktion portieren

Entfernen Sie die Regeln für die Serialisierung von Java-Objekten und den Namen jedes Protokollfeldes. Sichern Sie die externe Darstellung des DTO mit Vertragstests und übertragen Sie nur die vom Skript benötigten Codecs.

### DTO, Felder und Polymorphismus

Speichern Sie Drahtnamen und Diskriminatorwerte beim Übertragen von Modellen: Die generierte Enum von Aktionen führt zu den expliziten Zweigen.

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

Führen Sie jeden historischen Objekttyp weg.

### Standard und Versionskompatibilität

Bestimmen Sie, was mit unbekannten, fehlenden und Nullfeldern zu tun ist, weisen Sie der Schaltung eine Version zu, wenn sich die Bedeutung des Körpers ändert.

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

Lesen Sie die alte Fiktion und die nicht unterstützte Version.

## Ergebnis prüfen

Vergleichen Sie die gleichen JSONs für Daten, Nullen, unbekannte Felder, Enum und verschachtelte Sammlungen.

## Was FFCrate unterstützt

Der Server Jackson kann hinter dem vorherigen API zurückbleiben. Wählen Sie für Rust explizit den Serialisierungsansatz und dessen Platz im Build-Graphen.

[FFCrate-Dokumentation](/de/guides/project-structure/) · [Primärquelle](https://github.com/FasterXML/jackson-core)
