# Kotlin Coroutines / Flow → FFCrate

Bibliothek · Benötigt einen Adapter

13.822 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/Kotlin/kotlinx.coroutines)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `StateFlow, SharedFlow, collectAsState` | use_sync_external_store und StoreSignal |
| `flatMapLatest, combine, debounce` | Generation ID, Snapshot, Worklet |

## Funktion portieren

Disassemble StateFlow/SharedFlow und buffer, wo die Verarbeitung des Koroutinenumfangs abgebrochen und koroutiniert werden kann Geben Sie den Status den Abonnenten als Momentaufnahme, führen Sie langfristige Operationen im Worklet- oder Hostdienst aus.

### StateFlow und collectAsState

Bestimmen Sie, ob der Stream einen aktuellen Wert oder nur Ereignisse hat. Erstellen Sie eine erste Momentaufnahme und melden Sie sich ab, wenn Sie gehen.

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

Überprüfen Sie Ihr Abonnement vor und nach der ersten Emission.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Transformationen und Annullierungen

Anstatt die Quelle automatisch zu wechseln, geben Sie eine aktive ID an. Verwenden Sie eigene Daten und individuelle Ergebnisereignisse, um zu berechnen.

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

Verwerfen Sie das vorherige Ergebnis auch bei einem Stornierungstransportfehler.

## Ergebnis prüfen

Überprüfen Sie auf Konfusion, Signalwiedergabe, Stornierung bei Pflege und Fehlerlieferung auf UI.

## Was FFCrate unterstützt

Die Auswahl des Dispatchers, der Rückdruck und die strukturelle Stornierung sind die Aufgaben des Adapters.

[FFCrate-Dokumentation](/de/libraries/worklets/) · [Primärquelle](https://kotlinlang.org/docs/flow.html)
