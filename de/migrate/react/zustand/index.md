# Status → FFCrate

Bibliothek · Kann umgezogen werden

59.165 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/pmndrs/zustand)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `create, vanilla store, subscribe` | `use_sync_external_store, StoreSignal` |
| `useStore(selector), shallow, persist` | use_memo und der versionierte Zustand |

## Funktion portieren

Heben Sie einen Rust-Store mit einem getippten Zustand an, geben Sie das ausgewählte unveränderliche Bild über use_sync_external_store an die Abonnenten zurück und bleiben Sie in einem versionierten Format bestehen.

### Erstellen eines Stores, Sets und Abonnements

Abonnieren und lesen Sie das Bild sauber. Das Store-Modell kann ein eigenständiger Rust-Typ bleiben.

**Исходная интеграция**

```tsx
import { create } from "zustand";

const useRevision = create<{ value: number; refresh: () => void }>(
  set => ({ value: 0, refresh: () => set(state => ({ value: state.value + 1 })) }),
);
export function Revision() {
  const { value, refresh } = useRevision();
  return <button onClick={refresh}>Revision {value}</button>;
}
```

**API FFCrate для переноса**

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

Update außerhalb der Komponente sollte den Abonnenten erreichen, ohne den Bildschirm neu zu erstellen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Selektoren und Persistenz

Speichern Sie die Ableitungen nach Eingaben.Um fortzufahren, verschieben Sie den Schlüssel, die Version und die Feldauswahl, bevor Sie eine neue Anwendung öffnen.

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

Überprüfen Sie den Teilschuss und die inkompatible Version des Gewölbes.

## Ergebnis prüfen

Ändern Sie die beiden unabhängigen Felder und stellen Sie sicher, dass der zweite Verbraucher nicht beim ersten aktualisiert wird.

## Was FFCrate unterstützt

Serialisierungsschema, Middleware und Zeitquelle werden durch die Anwendung bestimmt.

[FFCrate-Dokumentation](/de/libraries/hooks/#api) · [Primärquelle](https://zustand.docs.pmnd.rs/)
