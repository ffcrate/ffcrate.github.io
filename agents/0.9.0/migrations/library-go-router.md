# go_router → FFCrate

Library · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `GoRoute, goNamed, pathParameters` | `file_routes!, Match::param` |
| `ShellRoute, StatefulShellRoute, redirect` | LayoutMatch, stack on tab, guard |

## Port the feature

Match GoRoute/ShellRoute/redirect, path and query with route files nested by UI and auth gate. Check two independent stacks for tab-shell.

### Path and parameters

Save the URL and named transitions as address building functions. Clear the setting and check before the request.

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

Compare direct entry and incorrect order ID.

### Shell, redirect and preservation

Describe which stack is saved for each shell branch. Apply the authorization rule before the direct link.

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

Switch tabs, check redirect and back.

[Example reference](/libraries/routing/)

## Verify the result

Compare direct URL, back, save tab stack and deferred deep link after login.

## What FFCrate supports

Embedded shell-branches and their restoration should be expressed explicitly.

[FFCrate documentation](/libraries/routing/) · [Primary source](https://pub.dev/packages/go_router)
