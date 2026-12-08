# Checkbox

Show a checked, unchecked or mixed state, as in a Select all control.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/checkbox/) · [Built-in example](/playground/embed/components/checkbox/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let archived = use_state(|| false);
    let toggle = on_press(|e| archived.update(e, |value| !value));
    view! { <Checkbox key={toggle} action={toggle} label="Enable the archive" state={*archived.get()}/> }
}
```

## Example

```rust
use ffcrate::{Align, CheckState, Node, component, hooks::Scope, view};

#[component]
fn checkbox(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let toggle = on_press(|e| checked.update(e, |value| !value));
    view! {
        <Column align={Align::Center} gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Verify item count" state={*checked.get()}/>
            <Checkbox key={41} action={0} label="Part of the operations are ready." state={CheckState::Mixed}/>
            <Checkbox key={42} action={0} label="The report is closed." state={true} enabled={false}/>
        </Column>
    }
}
```

## Methods

- `new` (`(u64, u64, text, impl Into<CheckState>)`) — Key, action, signature and status.
- `CheckState` (`Unchecked / Checked / Mixed`) — Three states of the indicator: the DOM uses false, true and mixed values.
- `enabled` (`bool`) — Switching availability.

### Independent choice

Keep the bulk in the model. At `Press` re-calculate the value and transfer it to the next render. A few bulk in the form can be changed independently.

### Mixed state

Show `CheckState::Mixed` in the list headline when a part of the lines is selected. The following click rule defines the application, for example, select all if only a part is selected.

[Rust API](/api/rust/ffcrate/struct.Checkbox.html)
