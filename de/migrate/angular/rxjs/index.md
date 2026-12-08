# RxJS → FFCrate

Bibliothek · Benötigt einen Adapter

31.727 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/ReactiveX/rxjs)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Observable, BehaviorSubject, unsubscribe` | `use_sync_external_store, StoreSignal` |
| `switchMap, combineLatest, debounceTime` | Abfrage-ID, saubere Funktion, Timer |

## Funktion portieren

Übertragen Sie das Verhalten jeder Pipe als Vertrag. Geben Sie switchMap als Stornierung eines vorherigen Auftrags an, concatMap als Warteschlange, shareReplay als Snapshot Ihres Lebens, getippte Ereignisse liefern.

### Snapshots und Clearing Abonnements

Setzen Sie den Adapter zwischen den Stream und den Snapshot, veröffentlichen Sie nur Werte, die die Benutzeroberfläche ändern können, und melden Sie sich von Lifecycle-Abonnements ab.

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

Melden Sie sich nach dem ersten Ereignis an, überprüfen Sie den Anfangswert und die Stornierung.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Kombination und veraltete Antworten

Die Bedingungen für die Löschung und den Quellumschaltvorgang sind zu verschieben; die Eingangsfusion und die Antwortfilterung sollten getrennte Funktionen sein.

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

Datei zwei Anfragen und ein verspätetes Ergebnis.

## Ergebnis prüfen

Vergleichen Sie die Spur, wenn Sie Rennen, Stornierung, Gegendruck und Single-Source-Fehler beantworten.

## Was FFCrate unterstützt

Universal Observable Library und RxJS-Scheduler sind in FFCrate nicht verfügbar.

[FFCrate-Dokumentation](/de/libraries/worklets/) · [Primärquelle](https://rxjs.dev/guide/overview)
