# Kombinieren → FFCrate

SDK · Benötigt einen Adapter

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Publisher, sink, AnyCancellable` | Außenbilder |
| `switchToLatest, debounce, receive(on:)` | Operation ID und Host Commands |

## Funktion portieren

Entfernen Sie Publisher/Subscriber, Scheduler und AnyCancellable. Konvertieren Sie die gewünschte Ausgabe in Nachrichten oder speichern Sie Snapshot, melden Sie sich vom Eigentümer ab, speichern Sie Fehler- und Rückdrucksemantik.

### Veröffentlichen, Versenken und Löschen

Unterstützung von Lifecycle-Abonnements und Fehlertyp: Wenn Sie häufig posten, legen Sie fest, welche UI-Images benötigt werden.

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

Entfernen Sie den Bildschirm und stellen Sie sicher, dass nach dem Schließen keine Änderungen vorgenommen werden.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Betreiber und Flusswechsel

Stellen Sie sich vor, Sie wechseln die aktive Quelle und stellen Sie sich die Zustellleitung in die Warteschlange. Der Benutzeroberflächenbesitzer wendet nur die gewünschte Antwort an.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Änderungen überprüfen**

Nach der Änderung des Abonnements liefern Sie ein verspätetes Ergebnis.

## Ergebnis prüfen

Replay verzögert die Lieferung, storniert und beendet den fehlgeschlagenen Publisher, der eine Antwort ausgibt, nachdem die Szene geschlossen wurde.

## Was FFCrate unterstützt

Combine wird in Swift-bound gespeichert oder unter Vertrag umgeschrieben.

[FFCrate-Dokumentation](/de/libraries/worklets/) · [Primärquelle](https://developer.apple.com/documentation/combine)
