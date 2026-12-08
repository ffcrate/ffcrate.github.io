# Anbieter / ChangeNotifier → FFCrate

Bibliothek · Kann umgezogen werden

5.248 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/rrousselGit/provider)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Provider, MultiProvider, context.read` | Dienstleistungen und Kontext |
| `ChangeNotifier, notifyListeners, Selector` | `StoreSignal, use_sync_external_store` |

## Funktion portieren

Wählen Sie den Eigentümer der Daten und die Lebensdauer jedes Anbieters. Transfer von Diensten, Daten durch Snapshots und use_sync_external_store, legen Sie die berechneten Werte in saubere Selektoren.

### Abhängigkeiten und Vererbung

Übertragen Sie Abhängigkeiten und Lebensbereiche. Baumverändernde Bedeutungen, sehen Sie durch den Kontext oder ein externes Bild.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Änderungen überprüfen**

Ersetzt einen Anbieter unter dem Teigbaum.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### ChangeNotifier und Verbraucher

Bereiten Sie eine unveränderliche Aufnahme vor, bevor Sie sich benachrichtigen und vom Lebenszyklus abmelden.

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

Aktualisieren Sie den Wert off-stage und entfernen Sie den Verbraucher.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Prüfen Sie, ob Sie eine Instanz für den gewünschten Bereich, zwei unabhängige Abonnements erstellen und den Zuhörer nach dem Schließen löschen.

## Was FFCrate unterstützt

Die Semantik des vererbten Rekonstruktionsflitters ist anders: Halten Sie das gewünschte Verhalten und messen Sie Updates.

[FFCrate-Dokumentation](/de/libraries/hooks/) · [Primärquelle](https://pub.dev/packages/provider)
