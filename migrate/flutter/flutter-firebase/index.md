# FlutterFire / Firebase → FFCrate

SDK · Needs an adapter

9,282 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/firebase/flutterfire)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `FirebaseAuth, authStateChanges` | port of authorization and external image |
| `FirebaseFirestore, FirebaseStorage, rules` | backend or service adapter |

## Port the feature

Separate Firebase Auth, Firestore, Storage, Analytics, and Messaging. Save Cloud contracts to services and adapters. Move each subservice and data independently.

### Entry and renewal session

Save the provider and the check/refresh agreement. The UI port does not change the service's authorization.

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

**Check your changes**

Check the expired token and update the two observers.

[Example reference](/libraries/hooks/#api)

### Firestore, Storage and Backend

Offline rules, transactions, SDK events and data protection are saved as separate test requirements.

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

**Check your changes**

Check for read failure, write conflict, and latency spread.

## Verify the result

Check the token after restart, subscribing in the background, push permissions and security rules on the test project.

## What FFCrate supports

There is no dedicated Firebase SDK in the FFCrate, and support for a particular service depends on its official interface.

[FFCrate documentation](/api/#ffcrate-auth-session) · [Primary source](https://firebase.google.com/docs/flutter/setup)
