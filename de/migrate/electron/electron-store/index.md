# Elektronenspeicher → FFCrate

Bibliothek · Teilabdeckung

5.032 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/sindresorhus/electron-store)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `schema, defaults, migrations` | Speichern und Verifizieren |
| `onDidChange, watch, clear` | Flashshot |

## Funktion portieren

Beschreiben Sie das Schema/die Standardeinstellungen und den Benutzerdatenpfad. Kopieren Sie den alten Snapshot, importieren Sie die Einträge mit der Version und legen Sie die Geheimnisse in den Systemspeicher.

### Datei, Schema und Standardwerte

Passen Sie das aktuelle Diagramm und fehlt / standard.Veröffentlichen Sie die neue Version erst nach vollständigem Lesen und Überprüfen.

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

Laden Sie eine alte Datei mit leeren und verpassten Feldern herunter.

### Einstellungen in mehreren Fenstern

Veröffentlichen Sie eine einzelne Einstellungsquelle für alle Instanzen und schreiben Sie den Reset-Vorgang als separate Aktion.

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

Setzen Sie die Einstellungen in einem Fenster zurück und überprüfen Sie das andere.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie Importe nach unterbrochenem Eintritt, inkrementeller Migration und Zwei-Fenster-Zirkulierung.

## Was FFCrate unterstützt

Das Elektronenspeicherformat und der onDidChange-Mechanismus sind nicht dasselbe wie der FFCrate Store.

[FFCrate-Dokumentation](/de/libraries/storage-options/) · [Primärquelle](https://github.com/sindresorhus/electron-store)
