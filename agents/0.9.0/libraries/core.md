# FFCrate core

Build a scene from state, handle actions and render its tree on a native Canvas or in the browser DOM.

Platforms — macOS · Windows · Web.

`Scene::view` builds a node tree from the model. The host forwards input to `Scene::update`, runs its window commands and renders the next tree.

Keep node keys stable to preserve focus, scroll position and editor state. The core supports `no_std` with `alloc`. An embedded board needs a host for input and painting.

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate --example counter
```

In the open window, press Increment. The meaning changes in the scene and the host will display a new tree.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let advance = on_press(|event| {
        let count = event.model.number("count").saturating_add(1);
        event.model.set("count", count.to_string());
    });
    let count = cx.model().number("count");

    view! {
        <Column gap={12.0}>
            <Text font_size={20.0} bold={true} text={format!("Completed tasks: {count}")}/>
            <Button key={advance} action={advance} label="Complete task"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let advance = on_press(|event| {
        let count = event.model.number("count").saturating_add(1);
        event.model.set("count", count.to_string());
    });
    let count = cx.model().number("count");

    view! { <Button key={advance} action={advance} label={format!("Add item · {count}")}/> }
}
```

## Rust API

### Scene and state

- [`Scene`](/api/rust/ffcrate/trait.Scene.html) Builds a tree, applies actions, and receives life cycle events.
- [`Model`](/api/rust/ffcrate/struct.Model.html) Stores the values and state of the assembled components.
- [`View`](/api/rust/ffcrate/struct.View.html) Determines the window and route for which the tree is built.
- [`Action`](/api/rust/ffcrate/struct.Action.html) Delivers event type, target key, value and coordinates.

### Nuts and Negations

- [`Node`](/api/rust/ffcrate/struct.Node.html) A node of text, container or interactive element.
- [`Ui`](/api/rust/ffcrate/struct.Ui.html) Measures wood, processes input and draws through Canvas.
- [`Canvas`](/api/rust/ffcrate/trait.Canvas.html) A drawing contract that the host implements.

## Limitations

- When your keys, select unique values inside the window. The key and action ID have different purposes.
