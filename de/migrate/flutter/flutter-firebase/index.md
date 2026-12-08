# Flutterfire / Firebase → FFCrate

SDK · Benötigt einen Adapter

9.282 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/firebase/flutterfire)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `FirebaseAuth, authStateChanges` | Port of Authorization und externes Image |
| `FirebaseFirestore, FirebaseStorage, rules` | Backend oder Service Adapter |

## Funktion portieren

Separate Firebase Auth, Firestore, Storage, Analytics und Messaging. Cloud-Verträge für Dienste und Adapter speichern. Jeden Subservice und Daten unabhängig verschieben.

### Einreise- und Verlängerungssitzung

Speichern Sie den Provider und die Check/Refresh-Vereinbarung. Der UI-Port ändert die Berechtigung des Dienstes nicht.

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

Überprüfen Sie das abgelaufene Token und aktualisieren Sie die beiden Beobachter.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Firestore, Storage und Backend

Offline-Regeln, Transaktionen, SDK-Events und Datenschutz werden als separate Testanforderungen gespeichert.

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

Überprüfen Sie Lesefehler, Schreibkonflikt und Latenzspread.

## Ergebnis prüfen

Überprüfen Sie das Token nach dem Neustart, abonnieren Sie im Hintergrund, Push-Berechtigungen und Sicherheitsregeln für das Testprojekt.

## Was FFCrate unterstützt

Es gibt keine dedizierte Firebase SDK in der FFCrate, und die Unterstützung für einen bestimmten Dienst hängt von der offiziellen Benutzeroberfläche ab.

[FFCrate-Dokumentation](/de/api/#ffcrate-auth-session) · [Primärquelle](https://firebase.google.com/docs/flutter/setup)
