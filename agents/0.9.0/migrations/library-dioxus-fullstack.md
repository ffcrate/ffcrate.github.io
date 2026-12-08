# Dioxus Fullstack → FFCrate

APIs and Standards Need an Adapter

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `#[server], server context, fullstack` | Typed HTTP port and server |
| `SSR, hydration, server_cached` | DOM SSR and Initial Model |

## Port the feature

Leave server Rust functions separately, export them through the usual URL and DTO. Collect SSR FFCrate with the same payload, check build and client status compliance.

### Server functions and auth

Move the URL and the body contract, save authorization and status processing. One interface allows you to use different adapters from the SSR and the client.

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

Check the absence of a session and the unavailability of the server.

### HTML, hydration and data

Select a public initial snapshot and stable keys. Cache on the server, limit the query area or secure shared content.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**Check your changes**

Compare HTML, hydration, and two different sessions.

[Example reference](/libraries/web/)

## Verify the result

Check cookies and 401, reconnection, direct URL opening and hydration mismatch.

## What FFCrate supports

The server_fn mechanism, automatic serialization and Dioxus server hooks are not imported.

[FFCrate documentation](/guides/web/) · [Primary source](https://dioxuslabs.com/learn/0.7/essentials/fullstack/)
