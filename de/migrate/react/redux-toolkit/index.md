# Redux Toolkit / RTK Query → FFCrate

Bibliothek · Teilabdeckung

11.249 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/reduxjs/redux-toolkit)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `createSlice, createReducer, dispatch` | enum Nachricht, netto reduzieren |
| `Provider, useSelector, createApi` | Kontext, use_memo, Datenport |

## Funktion portieren

Modelliere Aktionen und Nutzdaten mit Rust-Enums und Reducer als Funktionen. Behalte Selektoren und Middleware-Reihenfolge bei. Portiere Tag-Invalidierung und Rollback aus RTK Query separat.

### Slice, Aktionen und Reducer

Immer-Patches werden durch Ändern der Rust-Felder im Reducer oder einer Kopie des Zustands ersetzt.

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

Play Wählen und Verlassen Sie die gleichen Eingänge.

### Anbieter, Selektoren und RTK Query

Der Quell-Snapshot wird zum Eingang von Selektoren. Refetch, Cache-Tags und Middleware RTK Query werden separat im Datenadapter zerlegt.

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

Senden Sie die Aktion und prüfen Sie nach aktuellen Selektoren, erneuter Abfrage und Stornierung beim Verlassen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Reproduzieren Sie die aufgezeichnete Sequenz von Aktionen und das Ergebnis einer optimistischen Mutation, wenn der Server ausfällt.

## Was FFCrate unterstützt

FFCrate bietet ein Modell und Abonnements, Middleware Redux und normalisierter Server-Cache werden von der Anwendung implementiert.

[FFCrate-Dokumentation](/de/libraries/hooks/) · [Primärquelle](https://redux.js.org/toolkit/rtk-query/overview)
