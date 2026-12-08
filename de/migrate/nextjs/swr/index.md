# SWR → FFCrate

Bibliothek · Teilabdeckung

32.492 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/vercel/swr)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `useSWR, key, fetcher` | Request ID und ausgewählte Quelle |
| `fallbackData, mutate, revalidateOnFocus` | Quellbild, Datenport und Reaktivierung |

## Funktion portieren

Nimm die Cache-Taste und den Fetcher heraus, markiere die Revalidierung im Fokus/Reconnect und mutieren. Gib einen Haken mit TTL und dem aktuellen Fehler. Halte den vorherigen Wert optimistisch.

### Der Schlüssel und das verspätete Ergebnis

Simulieren Sie die ausgeschaltete Taste ohne Befehl, speichern Sie die Deduplizierung und filtern Sie die Antwort nach der aktuellen Kennung.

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

Schalten Sie den Schlüssel zum Abschluss und überprüfen Sie den letzten Eintrag.

### Revalidieren, mutieren und initialDaten

Cache, Frische und Fokusreaktion sind separate Lösungen. Sammeln Sie den ersten SSR-Schuss aus dem gleichen FallbackData.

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

Mutation und nachfolgender Fokus geben die alte Bedeutung nicht zurück.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Vergleichen Sie Anrufe von zwei Abonnenten, Tab-Returns, Offline-Fehler und optimistisches Rollback.

## Was FFCrate unterstützt

Automatische SWR- und Mutations-Cache-Zuweisungen sind im FFCrate nicht enthalten.

[FFCrate-Dokumentation](/de/libraries/hooks/) · [Primärquelle](https://swr.vercel.app/docs/getting-started)
