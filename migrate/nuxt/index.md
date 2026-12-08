# Nuxt → FFCrate

Choose a Nuxt route and preserve its rendering mode, initial data and URL.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `pages/[id].vue, NuxtLayout, useRoute` | `file_routes!, LayoutMatch, recognize` |
| `useAsyncData, refreshNuxtData` | Resource, sequence of requests |
| `server/api, runtimeConfig, routeRules` | HTTP API and server configuration |
| `defineNuxtPlugin, useState, route middleware` | Services, Scope, itinerary policy |
| `ClientOnly, payload, prerender` | DOM session, initial Model, fallback |

## Port the feature

Move one screen to the same input data.

### Pages, layouts and params

Keep the public route and pass the matched id into the page. Both views render the same heading from that parameter.

```vue
<script setup lang="ts">
const route = useRoute();
</script>

<template>
  <h1>Order {{ route.params.id }}</h1>
</template>
```

`route_title.rs`

```rust
fn order_page(id: &str) -> ffcrate::Node {
    ffcrate::view! { <Heading level={1} text={format!("Order {id}")}/> }
}
```

**Check your changes**

Open /orders/42 with the route registered. Verify the heading Order 42 and separately check the host's missing-route response.

### useAsyncData and relevant data

Determine the key parameters, the moment of the initial shot and the behavior of the repeated request. Store the signature of the current operation in the screen model.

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

**Check your changes**

Change the setting before the request is completed, then wait for both answers.

### Nitro and server data

Leave the internal environment variables at the server, send the public projection to the UI. Specify the status, headers and body of each route.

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

Make sure the 401 and the redirect match and the public build does not contain server variables.

### Plugins, Status and Middleware

Transfer the injections to typed Rust services. Separate the source of the state for the SSR. Perform security checks at the right host and server.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Check your changes**

Substitute the API in the test and check the different credentials.

[Example reference](/libraries/hooks/#api)

### Hydration and pre-rendering

Only start client functions after mounting. Prerender public URLs with the same language and data that the browser will read.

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

Check the same signatures before and after Wasm and direct transition when the network is disabled.

[Example reference](/libraries/web/)

61,190 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/nuxt/nuxt)

## Comparison with FFCrate

### HTML and file pages

#### `Nuxt`

Nuxt links pages, layouts, and SSR loads in a single Vue ecosystem.

[Project documentation](https://nuxt.com/docs)

#### FFCrate

FFCrate links typed Rust routes to Scene and generates the same interface for native and Web. HTML export and hydration are available for the web.

[FFCrate documentation](/guides/web/)

### Transition between screens

#### `Nuxt`

Nuxt maintains a common layout and uploads route data through its composables.

[Project documentation](https://nuxt.com/docs/4.x/getting-started/data-fetching)

#### FFCrate

FFCrate stores a screenshot in NavigationStack and allows separation between a clean model, a bootloader, and an individual host.

[FFCrate documentation](/libraries/routing/)

## Record the original behavior

Write down pages, route rules, Nitro endpoints, useAsyncData, payload, and server redirects for a single page.

## Port the view

Match the pages to the FFCrate file router. Give the HTML from the FFCrate SSR host the same origin and create the same primary image for the DOM/Wasm.

## Data and host

Remove Nuxt server/api to the old HTTP service or contract, saving caching and headers. Separate browser and server state, update data and error handling.

## Compare both versions

Perform queries with and without cookies, compare pre-render and client transition, play stale payload and TTL expiration.

[Project documentation](https://nuxt.com/docs)

## Libraries and tools

- [Tailwind CSS](/migrate/nuxt/tailwind/index.md)
- [Nuxt and Nitro](/migrate/nuxt/nuxt/index.md)
- [Vitest](/migrate/nuxt/vitest/index.md)
- [Pinia](/migrate/nuxt/pinia/index.md)
- [Vue Router](/migrate/nuxt/vue-router/index.md)
- [Vue I18n](/migrate/nuxt/vue-i18n/index.md)
