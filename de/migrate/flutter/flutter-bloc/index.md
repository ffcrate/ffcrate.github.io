# Bloc / flutter_bloc → FFCrate

Bibliothek · Kann umgezogen werden

12.496 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/felangel/bloc)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Bloc, Cubit, emit` | Scene Reducer und Nachrichtentypen |
| `BlocBuilder, BlocListener, buildWhen` | Foto von Shop, Scope, use_effect |

## Funktion portieren

Belassen Sie ab sofort offensichtliche Ereignisse und Übergänge. BlocBuilder wird durch ein Abonnement für einen Snapshot ersetzt, BlocListener wird durch einen Aufräumeffekt ersetzt, Repository wird durch einen getippten Dienst ersetzt.

### Ereignisse, Zustände und Emit

Vergleichen Sie Zustände und Ereignisse, halten Sie die Reihenfolge ihrer Verarbeitung, schreiben Sie Befehle und Netzwerkeffekte aus dem sauberen Teil.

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

Führen Sie den gleichen Nachrichtenverlauf aus und vergleichen Sie das Ergebnis.

### BlocBuilder, Verbraucher und Nebenwirkungen

Der Bildschirm liest das Bild, die Navigationsaktion und die Snackbar führen einen separaten Befehl aus. Verwenden Sie die erforderliche Projektion, um die Updates zu begrenzen.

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

Das neue Bild aktualisiert die Benutzeroberfläche, ohne den alten Befehl erneut zu senden.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Vergleichen Sie die Reihenfolge der Zustände, wenn die beiden Ereignisse Rennen und der Bildschirm schließen.

## Was FFCrate unterstützt

Die Priorität nach Ereignistyp und Debounce muss im Anhang definiert werden.

[FFCrate-Dokumentation](/de/libraries/core/) · [Primärquelle](https://bloclibrary.dev/)
