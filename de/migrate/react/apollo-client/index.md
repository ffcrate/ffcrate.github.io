# Apollo Client FFCrate

Bibliothek · Teilabdeckung

19.781 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/apollographql/apollo-client)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `gql, useQuery, errorPolicy` | Port GraphQL, DTO und Ergebnis |
| `InMemoryCache, typePolicies, fetchPolicy` | Entitätstabelle und Snapshot-Abonnement |

## Funktion portieren

Speichern Sie GraphQL-Operationen und Fehlerverträge. Finden Sie typePolicies, fetchPolicy und Objekt-IDs. Führen Sie Abfragen durch Ihren Transport durch und geben Sie eine Normalisierungsschicht ein, wenn der Client davon abhängig ist.

### GraphQL-Operationen und Fehler

Hinterlassen Sie Abfragen und Variablen im API-Adapter, und der GraphQL-Körper wird selbst bei 200 als Daten und Fehler behandelt.

`http_client.rs`

```rust
use std::{collections::BTreeMap, time::Duration};

struct Request {
    method: &'static str,
    path: String,
    headers: BTreeMap<&'static str, String>,
    body: Vec<u8>,
    timeout: Duration,
}

struct Response {
    status: u16,
    body: Vec<u8>,
}

#[derive(Debug, PartialEq, Eq)]
enum Error {
    Transport(String),
    Status(u16),
}

// Supply an OS or browser adapter with your request/response semantics.
trait Http {
    fn send(&self, request: Request) -> Result<Response, String>;
}

fn load_order(http: &dyn Http, id: u64, token: &str) -> Result<Vec<u8>, Error> {
    let response = http
        .send(Request {
            method: "GET",
            path: format!("/api/orders/{id}"),
            headers: BTreeMap::from([
                ("accept", "application/json".to_owned()),
                ("authorization", format!("Bearer {token}")),
            ]),
            body: Vec::new(),
            timeout: Duration::from_secs(8),
        })
        .map_err(Error::Transport)?;
    match response.status {
        200..=299 => Ok(response.body),
        status => Err(Error::Status(status)),
    }
}
```

**Änderungen überprüfen**

Geben Sie HTTP 200 mit Fehlern zurück, dann Teildaten.

### Cash und Normalisierung

Behalte stabile Objekt-IDs und Merge-Regeln. Implementiere Cache-Invalidierung und GraphQL-Abonnements im Adapter.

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

Aktualisieren Sie die Entität in der Karte und zwei Listen gefunden.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie Referenzentitäten, Paginierung, Cache-Ungültigkeit und GraphQL-Fehler auf HTTP 200.

## Was FFCrate unterstützt

Die ffcrate-network GraphQL-Funktion überprüft die Verfügbarkeit des Endpunkts. es bietet keinen Apollo-ähnlichen Client, Cache oder Abonnements.

[FFCrate-Dokumentation](/de/api/#ffcrate-network) · [Primärquelle](https://www.apollographql.com/docs/react/caching/overview)
