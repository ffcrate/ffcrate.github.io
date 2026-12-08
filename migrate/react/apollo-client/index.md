# Apollo Client → FFCrate

Library · Partial coverage

19,781 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/apollographql/apollo-client)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `gql, useQuery, errorPolicy` | Port GraphQL, DTO and Result |
| `InMemoryCache, typePolicies, fetchPolicy` | Entity table and snapshot subscription |

## Port the feature

Save GraphQL operations and error contracts. Find typePolicies, fetchPolicy, and object IDs. Perform queries through your transport and enter a normalization layer if the client depends on it.

### GraphQL Operations and Errors

Leave queries and variables in the API adapter, and the GraphQL body is treated as data and errors even at 200.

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

Return HTTP 200 with errors, then partial data. Compare the display policy.

### Cash and normalization

Keep stable object IDs and merge rules. Implement cache invalidation and GraphQL subscriptions in your adapter.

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

Update the entity found in the card and two lists.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check reference entities, pagination, cache invalidation, and GraphQL errors on HTTP 200.

## What FFCrate supports

The ffcrate-network GraphQL feature checks the availability of the endpoint. It does not provide Apollo-like client, cache, or subscriptions.

[FFCrate documentation](/api/#ffcrate-network) · [Primary source](https://www.apollographql.com/docs/react/caching/overview)
