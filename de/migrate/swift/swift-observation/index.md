# Schnelle Beobachtung → FFCrate

APIs und Standards können verschoben werden

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `@Observable, @State, withObservationTracking` | State and Scope, Berechnung per Foto |
| `Observation callbacks, @Bindable` | `StoreSignal, use_sync_external_store` |

## Funktion portieren

Wenn Sie einen unveränderlichen Schnappschuss eines Zustands sammeln, schreiben Sie für Bindung Aktion, anstatt einen veränderbaren Link zu teilen, für Beobachtungen außerhalb des Baums use_sync_external_store .

### Modell, Zustand und Ablesung

Nehmen Sie die Variableneingaben aus dem Objekt, das Sie beobachten, und die Auswahl einer Instanz reicht als Ihren eigenen Zustand aus.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**Änderungen überprüfen**

Überprüfen Sie die Änderung von zwei unabhängigen Objekten.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Verhältnis zum bestehenden Modell

Während die Swift-Quelle gespeichert ist, posten Sie ein getipptes Bild nach der Änderung, pflegen und löschen Sie das Abonnement an der Grenze.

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

Ändern Sie das Modell außerhalb des Bildschirms und stellen Sie sicher, dass Sie es aktualisieren.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Starten Sie den Bildschirm nach dem Ersetzen des Objekts neu, vergleichen Sie die Aktualisierung einzelner Abonnenten und die Frische des Werts.

## Was FFCrate unterstützt

Es gibt kein automatisches Lese-Tracking von @Observable in Rust.

[FFCrate-Dokumentation](/de/libraries/hooks/) · [Primärquelle](https://developer.apple.com/documentation/observation)
