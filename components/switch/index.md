# Switch

Turn a setting on or off and expose its current state.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/switch/) · [Built-in example](/playground/embed/components/switch/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let sounds = use_state(|| true);
    let toggle = on_press(|e| sounds.update(e, |value| !value));
    view! { <Switch key={toggle} action={toggle} label="The sound of notifications" checked={*sounds.get()}/> }
}
```

## Example

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn switch(cx: &mut Scope<'_>) -> Node {
    let enabled = use_state(|| true);
    let toggle = on_press(|e| enabled.update(e, |value| !value));
    view! {
        <Column align={Align::Center}>
            <Switch key={toggle} action={toggle} label="Automotive Update" checked={*enabled.get()}/>
        </Column>
    }
}
```

## Methods

- `new` (`(U64, U64, text and bool)`) — Key, action, signature and state on.
- `enabled` (`bool`) — Allows you to change the settings.

### Immediate settings

Use for parameters such as "Show ratings." At `Press` update the bullet value in the model and apply the setting to the rest of the screen.

### The sustainable name

The signature describes the setting in both positions. in DOM the value is declared separately through the switch semantics.

[Rust API](/api/rust/ffcrate/struct.Switch.html)
