# TanStack Query → FFCrate

Bibliothek · Teilabdeckung

50.805 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/TanStack/query)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `queryKey, queryFn, enabled` | typisierter Schlüssel und Anforderungs-ID |
| `staleTime, gcTime, initialData` | Haushaltsmittel- und Frischepolitik |
| `useMutation, onMutate, invalidateQueries` | Aktion, Rollback-Snapshot, Adress-Refresh |
| `QueryClientProvider, HydrationBoundary` | StoreSignal, Abonnement, Server-Image |

## Funktion portieren

Behalte Query-Schlüssel und Regeln für veraltete Daten. Gib wartenden und fehlgeschlagenen Anfragen eigene Zustände. Lege fest, welche Mutationen offline warten dürfen.

### Schlüssel und Ausführung des Antrags

The view consumes one pending, failed or ready result for the active order. Keep query keys, freshness and cancellation in the caller.

```tsx
import type { UseQueryResult } from "@tanstack/react-query";

export function Order({ result }: { result: UseQueryResult<{ title: string }> }) {
  if (result.isPending) return <p>Loading order…</p>;
  if (result.isError) return <p>{result.error.message}</p>;
  return <h1>{result.data.title}</h1>;
}
```

`order_result.rs`

```rust
use ffcrate::{Node, view};

fn order(result: Option<Result<&str, &str>>) -> Node {
    match result {
        None => view! { <Text text="Loading order…"/> },
        Some(Err(message)) => view! { <Text text={message}/> },
        Some(Ok(title)) => view! { <Heading level={1} text={title}/> },
    }
}
```

**Änderungen überprüfen**

Feed the same pending, failed and ready results to both views and compare their text.

### Cash, staleTime und GC

TTL und Speicherzeit separat festlegen. MemoryCache begrenzt den Speicher. Zeitstempel, Hintergrundaktualisierung und Deduplizierung werden um ihn herum implementiert.

`memory_cache.rs`

```rust
#[cfg(feature = "cache")]
use ffcrate::cache::{Limits, MemoryCache};

#[cfg(feature = "cache")]
fn thumbnail(
    cache: &mut MemoryCache<Vec<u8>>,
    key: &str,
    load: impl FnOnce() -> Vec<u8>,
) -> Vec<u8> {
    if let Some(bytes) = cache.get(key) {
        return bytes.clone();
    }
    let bytes = load();
    let _ = cache.insert(key.to_owned(), bytes.clone(), bytes.len() as u64);
    bytes
}

#[cfg(feature = "cache")]
fn thumbnails() -> MemoryCache<Vec<u8>> {
    MemoryCache::new(Limits {
        max_total_bytes: Some(32 * 1024 * 1024),
        ..Limits::default()
    })
}
```

**Änderungen überprüfen**

Simulieren Sie frische Aufzeichnung, Verrottung und Verschiebung am Limit.

### Mutationen und Behinderungen

Beschreiben Sie den optimistischen Patch, sein Backup und die betroffenen Schlüssel, verwenden Sie Sequenz oder Idempotenz auf dem Server für parallele Änderungen.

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

Return 409 während des optimistischen Updates und vergleichen Sie die Listenwiederherstellung.

### Abonnement und erstes Bild

Verbinden Sie die Ansicht mit einem einzigen Keyshot, und der Server füllt nur sichere Daten im Voraus aus. Verwenden Sie das Host-Ereignis, um sich bei der Rückkehr zu aktualisieren.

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

Das SSR und das erste Kundenergebnis sind gleich, das Abonnement wird bei der Abreise gelöscht.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Öffne zwei Verbraucher einer Query. Prüfe Wiederverwendung, Abbruch und erneutes Abonnieren. Trenne bei einer Mutation die Verbindung und prüfe Retry oder Rollback.

## Was FFCrate unterstützt

FFCrate liefert Ressourcen-Cache und Netzwerkstatus. Deduplizierung, Invalidierung, Wiederholungen und Rücknahme optimistischer Änderungen liegen bei der App.

[FFCrate-Dokumentation](/de/api/#ffcrate-cache) · [Primärquelle](https://tanstack.com/query/latest/docs/framework/react/overview)
