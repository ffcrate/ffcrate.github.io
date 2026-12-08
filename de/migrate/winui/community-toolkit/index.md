# CommunityToolkit.Mvvm / Maui → FFCrate

Bibliothek · Benötigt einen Adapter

3.777 GitHub · CommunityToolkit.Mvvm Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/CommunityToolkit/dotnet)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `ObservableObject, RelayCommand` | typisiert Reduce und enabled |
| `WeakReferenceMessenger, ObservableValidator` | Bild, Umfang und explizite Reinigung |

## Funktion portieren

Erfinden Sie RelayCommand, ObservableProperty, Messenger, Verhaltensweisen und Plattformerweiterungen. Verschieben Sie Befehle in Aktion, Eigenschaften in getippten Zustand und Abonnements für saubere Hooks.

### ObservableObject und Teams

Drücken Sie den generierten Setter als Rust aus, CanExecute aus dem Modell.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie die Aktion vor und nach der Änderung.

### Messenger, Validierung und DI

Verdünnen Sie die Bus-Ereignisse und persistierten Snapshot. Legen Sie die Formularfehler neben die Felder und setzen Sie sie beim Bearbeiten zurück.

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

Schließen Sie den Empfänger der Veranstaltung und wiederholen Sie die Publikation.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Schauen Sie sich CanExecute an, stornieren Sie den Befehl async, Lifecycle-Abonnements und speichern Sie den Fokus nach dem Übergang.

## Was FFCrate unterstützt

Generatoren und XAML-Verhaltens-Toolkit laufen nicht innerhalb von Rust.

[FFCrate-Dokumentation](/de/libraries/hooks/) · [Primärquelle](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/)
