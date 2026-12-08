# AndroidX Navigation → FFCrate

Library · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `NavHost, composable(), navArgument` | file_routes!, route and type check |
| `popBackStack, SavedStateHandle` | NavigationStack and Refurbished Model |

## Port the feature

Rewrite graph destinations, arguments, saved state handle and system back to routes and NavigationStack. Save App Link filters and identifiers for cold start.

### NavGraph and route arguments

Divide the configuration of the graph into file routes, layout and explicit reading of the parameter.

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

Check the mandatory setting and 404.

### SavedStateHandle and Android Back

Transmit the recording state to its instance key. Save the hardware button and system activation processing separately.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**Check your changes**

Check back with the restored screen after the restart.

[Example reference](/libraries/routing/)

## Verify the result

Run restart, deep link to the nested screen and system back with an open keyboard.

## What FFCrate supports

Predictive back and automatic serialization of savedStateHandle require verification and an adapter.

[FFCrate documentation](/libraries/routing/) · [Primary source](https://developer.android.com/guide/navigation)
