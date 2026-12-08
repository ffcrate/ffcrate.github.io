# Navigation and deep links

Match a file-based route, preserve state when going back and open an app from a deep link.

Platforms — macOS · Windows · Web.

`NavigationStack` holds a separate draft, focus and scroll position for each entry. Back returns to the previous entry and its state.

On desktop, register a URL scheme so the OS can open a deep link in the app. In the browser, the router matches the path and parameters and handles history.

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate-gallery
```

In File layouts, enter the chart, scroll the magazines and switch between Summary and Details.

## JSX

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

## Usage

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

    stack.render(|_| {
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

## Rust API

### File routes

- [`file_routes!`](/api/rust/ffcrate/macro.file_routes.html) - Forms routes at the assembly stage.
- [`recognize`](/api/rust/ffcrate/routing/fn.recognize.html) Finds the route and its dynamic parameters.
- [`Match::render_layouts`](/api/rust/ffcrate/routing/struct.Match.html#method.render_layouts) - Inserts the page in the nested Slot.
- [`Match::dispatch_layouts`](/api/rust/ffcrate/routing/struct.Match.html#method.dispatch_layouts) - Transmits the action to the handlers of the active shell.

### The flow and transitions

- [`NavigationStack`](/api/rust/ffcrate/struct.NavigationStack.html) Stores a sequence of instances of screens in the model.
- [`NavigationStack::render`](/api/rust/ffcrate/struct.NavigationStack.html#method.render) - Links the performance to the current stack recording.
- [`Screen::key`](/api/rust/ffcrate/struct.Screen.html#method.key) Removes the node key from the identity of a particular screen.
- [`DeepLinks`](/api/rust/ffcrate/struct.DeepLinks.html) - Analysis of the link and verification of registration of the application.

## Limitations

- In the browser, the transitions work in the page history. To return from the browser to the native application, register your URL scheme in the OS package.
