# Vue Router → FFCrate

Library · Can be moved

4,715 stars GitHub · Vue Router 4 at 2026-12-04. [Source of indicator](https://github.com/vuejs/router)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `createRouter, path, useRoute` | `file_routes!, recognize` |
| `RouterView, beforeEach, KeepAlive` | `LayoutMatch, NavigationStack, guard` |

## Port the feature

Attach named paths, nested outlet and parameters to the route table of FFCrate and Slot. Store the scripts from beforeEach as a check in the application router.

### Routes and parameters

Save the specificity of the routes, the type parameter and the 404. Named routes, arrange the functions of link formation.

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

Compare static and dynamic path intersections.

### RouterView, Guards and Back

Describe which page is going through the transition and which check is blocking the login. KeepAlive express the instance data in the stack.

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

Cancel the guard entrance and check the history.

[Example reference](/libraries/routing/)

## Verify the result

Check the base path, change the parameter for the same instance, guard and history.

## What FFCrate supports

Download components and keep-alive Vue are replaced by screen identity management in NavigationStack.

[FFCrate documentation](/libraries/routing/) · [Primary source](https://router.vuejs.org/guide/)
