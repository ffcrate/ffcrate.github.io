# Dioxus Router → FFCrate

Library · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Routable, Route, Layout` | file_routes!, recognize and typed parameter |
| `Link, use_navigator, navigation history` | `Link, NavigationStack, deep links` |

## Port the feature

Match Routable enum, outlet, and use_navigator with route files, typed arguments, and NavigationStack.

### Types, enum and nested routes

Save the URL shape and route mapping, don't rely on macro compatibility. Move nested layouts across branches.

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

Check 404, percent-encoded parameters and nested segment.

### Link and Navigator

Compare stack/window scoping, browser back and address bar. Give each instance its own key.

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

Check push, replace, and restore the previous record.

[Example reference](/libraries/routing/)

## Verify the result

Check nesting layout, back, interop deep link and save settings.

## What FFCrate supports

Dioxus routing tree and macro are not directly compatible with FFCrate.

[FFCrate documentation](/libraries/routing/) · [Primary source](https://dioxuslabs.com/learn/0.7/essentials/router/)
