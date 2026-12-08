# NavigationStack

Open a new screen and restore the previous screen's state when going back.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/navigation-stack/) · [Built-in example](/playground/embed/components/navigation-stack/)

## JSX

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let back = on_press(|e| { NavigationStack::load(e.model, window, "report", "list").pop(e.model); });
    let pages = NavigationStack::load(cx.model(), window, "report", "list");
    pages.render(|screen| view! { <Column gap={10.0}>
        <Text text={screen.route()}/>
        <Button key={back} action={back} label="Back to" enabled={pages.can_pop()}/>
    </Column> })
}
```

## Example

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn navigation_stack(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let root = knob(cx, "navigation-stack", "start").to_owned();
    let stack_name = format!("storybook-nav:{root}");
    let next = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).push(e.model, "details");
    });
    let previous = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, &stack_name, &root);
    stack.render(|screen| {
        if stack.can_pop() {
            view! {
                <Column gap={10.0}>
                    <Text text="Project Atlas"/>
                    <Button key={previous} action={previous} label="Back to"/>
                </Column>
            }
        } else {
            view! {
                <Column gap={10.0}>
                    <Text text={screen.route()}/>
                    <Input key={screen.key(1)} placeholder="Black before the passage"/>
                    <Button key={next} action={next} label="Opening details"/>
                </Column>
            }
        }
    })
}
```

## Methods

- `load` (`(&Model, window, name, root route)`) — Loads a separate window stack.
- `push / replace` (`(&mut Model and the route`) — Creates a new instance of the screen.
- `pop / pop_to_root` (`&mut Model`) — Returns saved screens and deletes taken recordings.
- `render` (`fn(&Screen) → Node`) — Creates an active screen tree through the transmitted circuit.

### Status of Visit

Open details, create a second copy of details and go back. `Screen::key` gives the editors and scrolls separate keys for each visit, even if the route coincides.

### Operations with steak

`push` adds a copy, `pop` returns the previous with its state, `replace` creates a new copy at the same depth. `pop_to_root` deletes the top records and their values. For URL use Link and file routes.

[Rust API](/api/rust/ffcrate/struct.NavigationStack.html)
