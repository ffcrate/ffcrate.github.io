# React Server Components / Server Actions → FFCrate

APIs and Standards · Need to add

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Server Component, use client` | `DOM SSR, Model, hydration` |
| `Server Action, use server, revalidatePath` | Documented Endpoint and Result |

## Port the feature

Separate the RSC stream, revalidation tags, and mutations from the UI. Save Server Actions to the old server API. Move the page to a deterministic state SSR for Wasm.

### The server tree and the client island

Transmit the model to the public in HTML. Client events belong to Wasm after hydration, server code remains server code.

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

Compare HTML without JS to the first values after Wasm launch.

[Example reference](/libraries/web/)

### Mutations and server boundaries

Leave authorization and mutation at the server, give the browser only the permissible contract.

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

Send the recording without a session, then repeat with the current one.

## Verify the result

Check the identity cookie, CSRF, failed action status and HTML/client on the same input.

## What FFCrate supports

FFCrate SSR provides HTML and does not understand React Flight, Server Actions wire protocol, or ISR.

[FFCrate documentation](/guides/web/) · [Primary source](https://nextjs.org/docs/app/getting-started/server-and-client-components)
