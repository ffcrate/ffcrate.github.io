# .NET MAUI Shell → FFCrate

APIs and standards · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `GoToAsync, Routing.RegisterRoute, QueryProperty` | file_routes!, recognize and DTO |
| `ShellItem, ShellSection, PopAsync` | NavigationStack to the area |

## Port the feature

Match URIs, route hierarchy, flyout, and tabs with FFCrate keys. Move one route to an existing host, keep the rest of the groups in separate stacks.

### Routes and query

Restore the exact URL and the agreed parameter bag with type checking.Do not transfer Shell objects to Rust ABI.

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

Check the direct entry with valid and invalid parameter.

### Tabs, stacks and returns

Distribute the stacks of tabs according to the state, determine the return commands for each depth and temporal dialogue.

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

Change the tab and go back to the previous position.

[Example reference](/libraries/routing/)

## Verify the result

Check back stack, deferred link, tab recovery, and subscription order.

## What FFCrate supports

FFCrate does not create a native .NET MAUI Shell. Implement the panel template in Node.

[FFCrate documentation](/libraries/routing/) · [Primary source](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/)
