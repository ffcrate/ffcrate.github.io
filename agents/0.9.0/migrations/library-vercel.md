# Vercel Platform → FFCrate

Service · Needs an adapter

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `vercel.json, rewrites, output` | Static Exports and HTTP Rules |
| `Serverless Functions, Edge, env` | server endpoint and configuration |

## Port the feature

Identify edge/node runtime, headers, redirects and paths of public assets. Static export can be hosted on static hosting, SSR run with your service with the same URL.

### Hosting, statics and redirects

Save the canonical path and rewrite for SPA. SSR handler place where it can execute the application host.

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

Open a deep path without a previous transition.

[Example reference](/libraries/web/)

### Server functions and secrets

Leave the server-only configuration in the runtime and check API routing regardless of the UI.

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

Check the cold request and make sure there are no secrets in customer exports.

## Verify the result

Check for fallback rewrite, correct Content-Type WASM, cache-control, network disconnection, and direct links.

## What FFCrate supports

Vercel-specific SSR/edge runtime API and ISR remain in the existing backend.

[FFCrate documentation](/guides/web/) · [Primary source](https://vercel.com/docs)
