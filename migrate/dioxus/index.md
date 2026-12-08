# Dioxus → FFCrate

Port an RSX component to JSX in Rust. Review signals, route matching and server functions separately.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `rsx!, Element, Props` | `view!, Node` |
| `Signal, use_signal, use_future` | `use_state, Worklet, Resource` |
| `Routable, Navigator, Outlet` | `file_routes!, render_layouts, NavigationStack` |
| `#[server]` | `Services, Scene::view` |
| `WebView, desktop menus` | `WindowSpec, Scene, AccessibleRole` |

## Port the feature

Move one screen to the same input data.

### From RSX to JSX in Rust

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```rust
use dioxus::prelude::*;

#[component]
fn OrderRow(title: String, urgent: bool) -> Element {
    rsx! {
        div {
            span { "{title}" }
            if urgent { span { "Urgent" } }
        }
    }
}
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Check your changes**

Toggle the flag and keep the enclosing row identity unchanged.

### Signals, effects and requests

Change `State` in a handler with `HookEvent`. Start background work from the handler or a mount effect and route its result back to the screen that requested it.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**Check your changes**

Trigger several updates quickly. Leave the screen during a request and confirm that the response does not update a different screen.

[Example reference](/libraries/hooks/#api)

### Typed route parameters and layouts

Keep existing paths. Match the route with `recognize` and parse its parameters into Rust types before choosing a screen. Recreate nested layouts and preserve per-visit state in the stack.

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

Open a route with a valid ID and then an unknown path. Go back and check the nested layout and the draft.

### Server functions and SSR

Keep server-only work behind an HTTP interface. Give the scene a service for that interface, with implementations for server rendering, browser requests and tests.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Check your changes**

Compare a successful response and a server error on both clients. Load the page with Wasm disabled to inspect the initial HTML.

[Example reference](/libraries/hooks/#api)

### Desktop windows and native rendering

List the screens that rely on WebView HTML or CSS. Rebuild those screens with FFCrate views. Configure the native window with `WindowSpec` and put accessibility roles on the nodes.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Check your changes**

Test window resizing, focus and display scaling on macOS and Windows.

[Example reference](/libraries/desktop/)

40,016 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/DioxusLabs/dioxus)

## Comparison with FFCrate

### Rust markup

#### `Dioxus`

Dioxus uses RSX for component trees, with signals for reactive state. Its full-stack tools can expose Rust server functions.

[Project documentation](https://dioxuslabs.com/learn/0.7/)

#### FFCrate

FFCrate uses JSX in view! to build Node values. Use Scene for explicit view and update methods or ComponentScene for a function component with hooks.

[FFCrate documentation](/libraries/macros/)

### Native window

#### `Dioxus`

Dioxus Desktop builds desktop UI through web rendering in System WebView.

[Project documentation](https://dioxuslabs.com/learn/0.7/guides/platforms/desktop/)

#### FFCrate

FFCrate adds its native Canvas host, window and OS commands. The browser DOM remains a standalone host of the same tree.

[FFCrate documentation](/libraries/desktop/)

## Record the original behavior

Compare variable signals, read-on-render, coroutine, Document APIs, and server functions. Build a Dioxus router call map.

## Port the view

Rewrite the RSX to view! or Node. Give the state to the scene or hooks FFCrate, for a linked list assign keys to the data.

## Data and host

Separate server functions from the client API. Leave a shared Rust domain. Configure the package for the actual FFCrate host and check the system modules.

## Compare both versions

Check the file nesting of routes, the storage of focus after moving the node, the first SSR frame and the number of remote calls.

[Project documentation](https://dioxuslabs.com/learn/0.7/)

## Libraries and tools

- [Tauri commands / WebView](/migrate/dioxus/tauri/index.md)
- [Playwright](/migrate/dioxus/playwright/index.md)
- [wgpu](/migrate/dioxus/wgpu/index.md)
- [Dioxus Fullstack](/migrate/dioxus/dioxus-fullstack/index.md)
- [Dioxus Router](/migrate/dioxus/dioxus-router/index.md)
