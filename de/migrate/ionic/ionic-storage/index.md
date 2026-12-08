# @ionic/storage → FFCrate

Bibliothek · Teilabdeckung

456 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/ionic-team/ionic-storage)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Ionic Storage create, drivers, keys` | Versionierte Export und Store |
| `get, set, remove, ready` | Snapshot und StoreSignal Verfügbarkeit |

## Funktion portieren

Speichern Sie den Namespace, das Schlüsselschema und den expliziten Export der vorhandenen App-Daten. Trennen Sie die native Datenbank, Präferenzen und Geheimnisse und verknüpfen Sie den Browserspeicher mit dem Ursprung.

### Treiber, Wertetyp und Migration

Speichern Sie die Typen und Regeln des fehlenden Schlüssels, bis Sie auf eine neue Ebene geschrieben werden.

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

Exportieren Sie einen Eintrag von SQLite und vom Browsertreiber und vergleichen Sie ihn.

### Überwachung und Wiedereinziehung

Der Startzustand ist zu starten, und die Benutzeroberfläche wird nach Abschluss der Aufzeichnung benachrichtigt.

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

Laufen Sie ohne Netzwerk und Wiederherstellen des Zustands nach dem Neustart.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Suchen Sie nach Updates mit Benutzerdaten, wiederholten Importen und verschiedenen Plattformtreibern.

## Was FFCrate unterstützt

Das Binärformat des alten Treibers hängt von der Plattform ab. Überprüfen Sie die Kopie der Daten, bevor Sie wechseln.

[FFCrate-Dokumentation](/de/libraries/storage-options/) · [Primärquelle](https://github.com/ionic-team/ionic-storage)
