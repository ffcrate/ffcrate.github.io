# shared_preferences → FFCrate

Bibliothek · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `getString, getBool, setInt` | Speicher- und Versionsschlüssel |
| `reload, SharedPreferencesAsync` | Zeichnung |

## Funktion portieren

Entladen Sie Schlüssel und Typen in einer Übergangsversion. Importieren Sie in einen getippten Speicher und speichern Sie die Migrationsversion. Geheimnisse und Big Data nehmen Präferenzen auf.

### Schlüssel und Typen

Notieren Sie Standard und Schlüsseltyp. Das Vorhandensein eines Schlüssels und dessen false/0 sind unterschiedliche Zustände beim Lesen alter Daten.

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

Überprüfen Sie das neue Profil ohne Schlüssel und aktualisieren Sie mit false/0.

### Konsistenz des Bildes

Für mehrere Besitzer synchronisieren Sie das Lesen nach der Aufnahme. Geben Sie den Beobachtern eine Aufnahme der Version.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Änderungen überprüfen**

Aktualisieren Sie die Einstellung aus einem anderen Fenster und überprüfen Sie beide Szenen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie die alte Version der Datei, die Standardwerte, den parallelen Zugriff und den Reimport nach einem Unfall.

## Was FFCrate unterstützt

Das allgemeine Format der Plattformpräferenzen ist nicht direkt mit dem Store kompatibel.

[FFCrate-Dokumentation](/de/libraries/storage-options/) · [Primärquelle](https://pub.dev/packages/shared_preferences)
