# Angular Router → FFCrate

Library · Partial coverage

7,426,634 npm · @angular/router downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@angular/router)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Routes, :id, RouterOutlet` | `file_routes!, recognize, layout` |
| `canActivate, resolve, Router.navigate` | Explicit verification, Resource, transition |

## Port the feature

Move the Route tree, guards, resolver, and outlet to typed paths and window/stack.The authorization layer should know the restored route and handle navigation when updating the session.

### Configuration and nested outlet

Move segments and order 404. Process query parameters as part of the URL, type path parameters.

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

Open the attached URL directly and check the layout.

### Guard, resolver and redirects

Save the permissions and the mandatory download until ready, and apply the result only to the active route instance.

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

Cancel the pending transition and check that the previous scene has survived.

## Verify the result

Check the canDeactivate for form, nested URL, reload on SSR, and redirect after login.

## What FFCrate supports

Auto boot Angular Route modules and DI guards are not performed in Rust.

[FFCrate documentation](/libraries/routing/) · [Primary source](https://angular.dev/guide/routing)
