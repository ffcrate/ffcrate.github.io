# SvelteKit → FFCrate

Framework · Partial coverage

20,936 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/sveltejs/kit)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `+page, +layout, +error` | file_routes!, recognize and fallback |
| `load, +page.server, actions` | HTTP contract, Resource and client image |

## Port the feature

Remove +layout/+page, load, actions and prerender. Pages move by URL, form actions to the server boundary, layout state to the individual scene owner.

### Files, layout and error

Save the settings and content of the general layout. Assign the server the correct HTTP status and the contents of the error.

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

Open a direct link with a valid and invalid parameter.

### Load, form actions and SSR

Move the SSR download and the form handler independently. In the UI, explicitly handle pending, error, and repetition.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**Check your changes**

Check the form without JS and after downloading Wasm if it is part of the product.

## Verify the result

Compare Submit without JS and in SPA, validation errors, redirect status, and returns.

## What FFCrate supports

SvelteKit load and server-action processing cannot be automatically substituted.

[FFCrate documentation](/guides/web/) · [Primary source](https://svelte.dev/docs/kit/introduction)
