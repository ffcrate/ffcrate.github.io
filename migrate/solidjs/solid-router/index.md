# Solid Router → FFCrate

Library · Partial coverage

1,333 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/solidjs/solid-router)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Router, Route, useParams` | file_routes!, LayoutMatch and Match:::param |
| `useNavigate, query, action` | Resource, Transition and HTTP Contract |

## Port the feature

Compare the URL pattern, parameters and data hooks. Download the data separately from the tree building and fix the dependent requests on the change of the route key.

### Route, params and layout

Save dynamic segments and fallback. Create a generic layout separate from pages that need saved draft.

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

Open the URL directly, then change the child route.

### Query and navigation activities

Check the source's up-to-date result with the route key. You can cancel the old request, but the UI still checks the ID.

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

Go back at the time of loading.

## Verify the result

Check the nested transition with the option, cancel the previous download and direct SSR.

## What FFCrate supports

Fine-grain resource tracking and preloading Solid Router have their own semantics.

[FFCrate documentation](/libraries/routing/) · [Primary source](https://docs.solidjs.com/solid-router)
