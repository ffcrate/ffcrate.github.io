# Nuxt and Nitro: FFCrate

Framework · Partial coverage

61,190 GitHub · Nuxt stars at 2026-12-04. [Source of indicator](https://github.com/nuxt/nuxt)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `pages, layouts, route middleware` | file_routes!, LayoutMatch and access verification |
| `server/api, useFetch, runtimeConfig` | HTTP Service and SSR Data |

## Port the feature

Separate pages/layouts, middleware, server routes and payload. Move the browser tree separately. Nitro HTTP and server routes can be saved behind a stable API.

### Pages, layouts and middleware

Match dynamic segments and fallback layout. Navigate and authorize the request at their original boundaries.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**Check your changes**

Check for direct login without session and reload after authorization.

### Nitro, load and general types

Save Nitro as long as you have its consumers. Give the customer only a public configuration and an agreed-upon status response.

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

Compare SSR status, body and redirect on the old and new paths.

## Verify the result

Compare answer without JS, SEO, redirect, TTL, front-end history, and pre-render for dynamic paths.

## What FFCrate supports

FFCrate SSR and static export are available, Nitro middleware and automatic serialization server state are not substituted.

[FFCrate documentation](/guides/web/) · [Primary source](https://nuxt.com/docs)
