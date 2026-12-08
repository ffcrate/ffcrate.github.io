# Radio

Show one mutually exclusive choice in a group.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/radio/) · [Built-in example](/playground/embed/components/radio/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, selected: bool) -> Node {
    let choose = on_press(|e| e.model.set("section", "offset"));
    view! { <Radio key={choose} action={choose} label="Offset printing" checked={selected}/> }
}
```

## Example

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn radio(cx: &mut Scope<'_>) -> Node {
    let selected = use_state(|| false);
    let choose = on_press(|e| selected.set(e, true));
    view! {
        <Column align={Align::Center}>
            <Radio key={choose} action={choose} label="Design" checked={*selected.get()}/>
        </Column>
    }
}
```

## Methods

- `new` (`(U64, U64, text and bool)`) — Key, action, signature and sign of choice.
- `enabled` (`bool`) — Can the option be activated?

### One option

Radio draw one point from the set. To select the full set, select RadioGroup, send each point ID and keep the selected ID in the model.

### The closed point

If an action is unavailable, keep the label visible and set `enabled(false)`. In the group handler, use `Action::target` to identify the action.

[Rust API](/api/rust/ffcrate/struct.Radio.html)
