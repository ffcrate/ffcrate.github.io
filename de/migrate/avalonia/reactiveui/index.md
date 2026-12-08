# ReactiveUI → FFCrate

Bibliothek · Benötigt einen Adapter

8.558 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/reactiveui/ReactiveUI)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `ReactiveObject, WhenAnyValue` | use_sync_external_store und Memo |
| `ReactiveCommand, WhenActivated, Dispose` | Scene Action, use_effect und Cleanup |

## Funktion portieren

Vergleichen Sie ReactiveCommand, WhenAnyValue und Aktivierungsbereiche mit Status und Abonnements.

### Reaktivzustand und Selektoren

Aktualisieren Sie das unveränderliche Bild des Modells entsprechend den gewünschten Änderungen, beschränken Sie den Vergleich auf die Projektion der gewünschten Felder.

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

Zwei Änderungen in einer Reihe sollten das letzte Bild ergeben.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Reactive Command und Aktivierung

Befehlsverfügbarkeit in berechenbare aktivierte Befehle übertragen; Abonnements für Aktivierungszonen schließen, um bereinigt zu werden.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Änderungen überprüfen**

Aktivieren Sie den Bildschirm erneut und prüfen Sie ein Abonnement.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie Stornierungsbefehle bei Pflege, Wiedergabeeigenschaften, Fokus und Fehler nach verzögerter Emission.

## Was FFCrate unterstützt

Rx-Scheduler und ReactiveUI-Berechnungsketten werden am Rand eines bestimmten Szenarios reproduziert.

[FFCrate-Dokumentation](/de/libraries/hooks/) · [Primärquelle](https://www.reactiveui.net/docs/)
