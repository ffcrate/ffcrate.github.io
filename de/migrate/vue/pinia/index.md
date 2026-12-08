# Pinia → FFCrate

Bibliothek · Kann umgezogen werden

14.776 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/vuejs/pinia)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `defineStore, state, actions` | Art und Wirkung des Szenenzustands |
| `getters, storeToRefs, $subscribe` | use_memo und use_sync_external_store |

## Funktion portieren

Zustand/Aktionen in Rust verschieben, Getters mit sauberen Funktionen verlassen und Bilder über Abonnements teilen.

### Status und Maßnahmen

Speichern Sie eine separate Instanz jedes Speichers und explizite Übergänge. Patchen Sie über Enum-Nachrichten oder schreiben Sie Rust-Felder.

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

Wiederholen Sie die Änderung und das Zurücksetzen der ausgewählten Bestellung.

### Getters, Subscriptions und SSR

Schließen Sie eine Momentaufnahme des Quellzustands an, erstellen Sie sie auf Anfrage, damit die Benutzerwerte nicht voneinander getrennt werden.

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

Öffnen Sie zwei unabhängige SSR-Sitzungen und aktualisieren Sie einen Shop.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie auf implizite Mutationen, Einzelfeldabonnement, Umfangsänderung und HMR-Interaktion.

## Was FFCrate unterstützt

Die Plugins Pinia und Vue devtools werden nicht ausgeführt.

[FFCrate-Dokumentation](/de/libraries/hooks/) · [Primärquelle](https://pinia.vuejs.org/introduction.html)
