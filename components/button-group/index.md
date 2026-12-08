# ButtonGroup

Join adjacent buttons visually while keeping their actions separate.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/button-group/) · [Built-in example](/playground/embed/components/button-group/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, previous: u64, next: u64) -> Node {
    view! {
        <ButtonGroup>
            <Button key={previous} action={previous} label="Back to"/>
            <Button key={next} action={next} label="Next."/>
        </ButtonGroup>
    }
}
```

## Example

```rust
use ffcrate::{Align, BuiltinIcon, Node, component, hooks::Scope, view};

#[component]
fn button_group(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 2_i32);
    let down = on_press(|e| count.update(e, |n| (n - 1).max(0)));
    let up = on_press(|e| count.update(e, |n| n.saturating_add(1)));
    view! {
        <Column align={Align::Center} gap={9.0}>
            <ButtonGroup>
                <Button key={down} action={down} label="Decrease" icon={BuiltinIcon::Minus}/>
                <Button key={up} action={up} label="Increase" icon={BuiltinIcon::Plus}/>
            </ButtonGroup>
            <Text text={format!("Instances: {}", count.get())}/>
        </Column>
    }
}
```

## Methods

- `new` (`Iterable<Button>`) — Buttons in visual group order.
- `Button::selected` (`bool`) — Marks the active button when the group controls the mode.

### Related actions

The group places the buttons in one line with a minimum scratch and straight angles. It is suitable for switching between records or jointly placed tools.

### Key and Action

Each button set a unique key and your own action ID. Save the choice status in the model and send `selected` a specific button. To select inter-excluding with the general keyboard navigation, use RadioGroup.

[Rust API](/api/rust/ffcrate/struct.ButtonGroup.html)
