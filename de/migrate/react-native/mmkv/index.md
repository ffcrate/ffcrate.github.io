# React Native MMKV → FFCrate

Bibliothek · Teilabdeckung

8.534 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/margelo/react-native-mmkv)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `MMKV getAllKeys, getString, delete` | Versionierte Export und Store |
| `useMMKVString, addOnValueChangedListener` | Store und use_sync_external_store |

## Funktion portieren

Entladen Sie in der aktuellen Version einen neutralen versionierten Satz von Schlüsseln und Werten. Öffnen Sie ihn im Temporary Store und veröffentlichen Sie ihn atomar nach Prüfung und übertragen Sie die Geheimnisse an ffcrate-secrets .

### Schlüsselformate und Migration

Exportieren Sie die Schlüssel über einen funktionierenden MMKV. Speichern Sie die Typen, Unicode-Werte und Version und lesen Sie sie erneut, bevor Sie sie veröffentlichen.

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

Versuchen Sie, nach der Unterbrechung zu wiederholen und stellen Sie sicher, dass die alten Daten lesbar bleiben.

### Gleichzeitiges Lesen und Zuhören

Lesen Sie die erste Aufnahme und senden Sie Benachrichtigungen nach der erfolgreichen Aufnahme.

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

Ändern Sie den Wert von einem anderen Bildschirm und stellen Sie sicher, dass das Bild aktualisiert wird.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie nach Reimporten nach Unterbrechung, Typen, Unicode-Werten und keine Diagnosegeheimnisse.

## Was FFCrate unterstützt

Der FFCrate-Speicher unterstützt mmap auf nativen Hosts. Das MMKV-Binärformat ist nicht kompatibel.

[FFCrate-Dokumentation](/de/libraries/storage-options/) · [Primärquelle](https://github.com/margelo/react-native-mmkv)
