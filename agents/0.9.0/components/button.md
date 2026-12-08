# Button

Trigger an action with a labeled or icon button. Show a loading state while the action runs.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/button/) · [Built-in example](/playground/embed/components/button/)

## JSX

```rust
use ffcrate::{ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let enabled = use_state(|| true);
    let run = on_press(|e| enabled.set(e, false));
    view! {
        <Button key={run} action={run} label="Start exporting"
                variant={ButtonVariant::Primary} enabled={*enabled.get()}/>
    }
}
```

## Example

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

## Methods

- `new` (`(u64, u64, impl Into<String>)`) — The button key, Press action ID and visible text.
- `variant` (`ButtonVariant`) — The color and visual weight of the action.
- `size / shape` (`ButtonSize / ButtonShape`) — Density and shape. Pill and Square are also available.
- `enabled / loading` (`bool / bool`) — Availability and pending completion.
- `selected` (`bool`) — The current value of the switched command.
- `leading / trailing` (`Node`) — The icon before or after the signature.
- `touch_target` (`bool`) — Increases the minimum pressing area.
- `align_content` (`Align`) — Horizontal position of text and icons inside the button.

### Options

Select `Primary` for the main action, `Secondary` or `Outline` for the neighboring buttons, `Ghost` for the small visual weight action and `Danger` for removal.

### Size and Sensor Introduction

The size is available from `Xs` to `Xl` with the height of 22, 26, 32, 38 and 44 logical pixels. Properties `touch_target` increase the area to 48. For the entire width button, use stretched Column. For fixed width, set the property `width` at the tag Button.

### Conditions

`loading(true)` keeps the label visible and prevents repeat activation until the operation finishes. `enabled(false)` disables the action and dims the button. Pass the current toggle state through `selected`.

### Icons and keyboard access

Use `leading` or `trailing` to place an icon before or after the label. For an icon-only button, pass `icon={<Icon …/>}` and provide an accessible name in `label`. On the web and desktop, Enter and Space activate the button.

[Rust API](/api/rust/ffcrate/struct.Button.html)
