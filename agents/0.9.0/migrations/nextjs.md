# Next.js → FFCrate

Port one URL and keep track of which data comes from the server and which actions run in the browser.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `app/page.tsx, [id], layout.tsx` | `file_routes!, recognize, render_layouts` |
| `Server / Client Components, hydration` | DOM Session, server image |
| `use server, route.ts, cookies` | HTTP server contract and UI adapter |
| `fetch cache, revalidateTag, router.refresh` | explicit cache and invalidation policy |
| `output: export, middleware, redirects` | Export of FFCrate and HTTP routing |

## Port the feature

Move one screen to the same input data.

### Page files, dynamics and Layout

Keep the public route and pass the matched id into the page. Both views render the same heading from that parameter.

```tsx
export default async function OrderPage(
  { params }: { params: Promise<{ id: string }> },
) {
  const { id } = await params;
  return <h1>Order {id}</h1>;
}
```

`route_title.rs`

```rust
fn order_page(id: &str) -> ffcrate::Node {
    ffcrate::view! { <Heading level={1} text={format!("Order {id}")}/> }
}
```

**Check your changes**

Open /orders/42 with the route registered. Verify the heading Order 42 and separately check the host's missing-route response.

### SSR, Customer Boundaries and Hydration

Move the Model-based HTML construction and give the client the same public snapshot.Customer events run after downloading Wasm.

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

Compare header and data before JS and after hydration, including shielding.

[Example reference](/libraries/web/)

### Server Actions and route handlers

Leave server mutations, session and authorization on the server, handle HTTP status and application error, and transfer the image securely to SSR.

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

Check 401, 403, record conflict and reopen route.

### Fetch, Revalidate and Relevance

Record which keys and events refresh the server data and browser view. Discard stale replies and invalidate the server cache explicitly.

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

After recording, update only the desired order and test for a late response.

### Statics, SPA and release

Separate static content, user data, and proxies. Save redirects and status codes where the server serves them.

**Check your changes**

Turn off the network after your first visit and only check the agreed public pages.

[Example reference](/libraries/web/)

143,948 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/vercel/next.js)

## Comparison with FFCrate

### HTML and the client scene

#### `Next.js`

Next.js combines server and client components around routes and layouts App Router.

[Project documentation](https://nextjs.org/docs/app/getting-started/server-and-client-components)

#### FFCrate

FFCrate uses one Rust-type scene for server HTML and client DOM. The same screen can be raised in a native host with a separate HTTP adapter.

[FFCrate documentation](/guides/web/)

### Preparation of web artefact

#### `Next.js`

Next.js supports static route export and proprietary assembly rules.

[Project documentation](https://nextjs.org/docs/app/guides/static-exports)

#### FFCrate

FFCrate packs static routes, Wasm, Assets and Service Worker, and for a simple project, they can be hosted on static hosting.

[FFCrate documentation](/libraries/web/)

## Record the original behavior

Invent App/Pages Router, RSC, Server Actions, cookies, ISR and middleware. Set headers and HTML for one public URL.

## Port the view

Run the selected URL through the server/proxy to the FFCrate SSR page. Move the shared components to Scene.The state first render is obtained through the same contract that powers Wasm.

## Data and host

Leave Server Actions, revalidation, session processing, and API keys in the server layer, explicitly prefetch, static export, and personalized data boundaries.

## Compare both versions

Compare status and headers, direct URL open without JS, hydration, authorization redirect, and offline mode for public resources only.

[Project documentation](https://nextjs.org/docs/app/guides/migrating)

## Libraries and tools

- [Playwright](/migrate/nextjs/playwright/index.md)
- [Tailwind CSS](/migrate/nextjs/tailwind/index.md)
- [React Router](/migrate/nextjs/react-router/index.md)
- [TanStack Query](/migrate/nextjs/tanstack-query/index.md)
- [Zod](/migrate/nextjs/zod/index.md)
- [SWR](/migrate/nextjs/swr/index.md)
- [React Server Components / Server Actions](/migrate/nextjs/server-components/index.md)
- [Vercel Platform](/migrate/nextjs/vercel/index.md)
