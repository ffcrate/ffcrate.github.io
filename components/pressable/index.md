# Pressable

Make custom content respond to presses and keyboard activation.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/pressable/) · [Built-in example](/playground/embed/components/pressable/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let press = on_press(|e| count.update(e, |n| n.saturating_add(1)));
    view! { <Pressable key={press} action={press} class="p-3 rounded-lg bg-control ripple">
        <Text text={format!("Press: {}", count.get())}/>
    </Pressable> }
}
```

## Example

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn pressable(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let confirm = on_press(|e| done.update(e, |checked| !checked));
    let note = if *done.get() {
        "Verified"
    } else {
        "Press the card."
    };
    view! {
        <Pressable key={confirm} action={confirm} class="p-3 bg-accent-soft rounded-lg ripple">
            <Text text={note}/>
        </Pressable>
    }
}
```

## Methods

- `action` (`u64`) — Activation by pointer or keyboard.
- `enabled` (`bool`) — Whether the node is involved in the processing of the actions.
- `ripple` (`Color`) — The color of the pressing effect. `ripple` Choose it on the subject.

### Proprietary content

Make a clickable card with an image and two signatures. Add a clear name through `accessible_name`, if the visible text is missing or unnamed.

### Pressure and gestures

Process `Press` in the scene. The pressure is confirmed when the indicator is released. The rotating parent takes the starting rotating. For thresholds and individual phases connect GestureDetector.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.pressable)
