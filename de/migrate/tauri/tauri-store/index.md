# Tauri Store: FFCrate

Bibliothek · Teilabdeckung

337.515 npm · @tauri-apps/plugin-store downloads für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-store)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Store.deserialize, LazyStore, entries` | prüfbar |
| `onKeyChange, set, save` | `StoreSignal, use_sync_external_store` |

## Funktion portieren

Exportieren Sie den ehemaligen JSON Store unter der Schemaversion. Passen Sie Werte und Lazy / Default-Verhalten an, importieren Sie den ffcrate-storage mit dem Atommarker.

### Speichern von Daten und neutralen Exporten

Speichern Sie die Schlüssel und ihre Typen, zählen Sie den Export auf der einzelnen Kopie, schließen Sie die Geheimnisse aus dem allgemeinen Set aus.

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

Überprüfen Sie die unbekannte Version und speichern Sie Unicode.

### Abonnement und Aufzeichnung der Einstellungen

Veröffentlichen Sie das Bild, nachdem Sie die Änderungen auf den Speicher angewendet haben, und entziehen Sie die Benutzeroberfläche von der Instanz, in der Sie schließen.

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

Ändern Sie die Einstellung im zweiten Fenster.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie den ersten dateifreien Lauf, wiederholen Sie ihn bei Unterbrechung und speichern Sie die alte Kopie.

## Was FFCrate unterstützt

Native Store FFCrate liest das JSON-Plugin nicht automatisch aus.

[FFCrate-Dokumentation](/de/libraries/storage-options/) · [Primärquelle](https://v2.tauri.app/plugin/store/)
