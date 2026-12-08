# Expo Router → FFCrate

Library · Partial coverage

12,051,432 npm · expo-router downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-router)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `app, _layout.tsx, [id].tsx` | `file_routes!, LayoutMatch, recognize` |
| `router.push, router.replace, Tabs` | NavigationStack and Tab Model |
| `Stack.Protected, Link, initialRouteName` | DeepLinks and route verification |

## Port the feature

Match app/s, called layout, dynamic segments, stacks and secure routes. Pass external URLs through the registered deep link, and parameters through the typed API.

### Files, settings and layouts

Save public segments and layout. Route groups, default page and typed ID match explicitly.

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

A direct URL opens the desired content and shell.

### Transitions, tabs and returns

Select when to create a new record and when to replace the top one. Each tab has its stack status.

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

When back after replace, check the absence of the previous page.

[Example reference](/libraries/routing/)

### Protected routes and dipllinks

Check the type and content of the external URL. Keep the URL of the waiting screen until you sign in, and the API authorization on the server.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Check your changes**

Repeat the cold start and return from the closed browser.

## Verify the result

Check link forwarding, routes within the tab, open authorization launch, and SSR for a public URL.

## What FFCrate supports

There are primitive routes. NativeTabs, guards, and some layout designs vary by API.

[FFCrate documentation](/libraries/routing/) · [Primary source](https://docs.expo.dev/router/introduction/)
