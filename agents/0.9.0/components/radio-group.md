# RadioGroup

Keep one selection across a group of options and let arrow keys move between them.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/radio-group/) · [Built-in example](/playground/embed/components/radio-group/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let night = use_state(|| false);
    let morning = on_press(|e| night.set(e, false));
    let evening = on_press(|e| night.set(e, true));
    view! {
        <RadioGroup key={cx.action("project")} label="Project">
            <Radio key={morning} action={morning} label="Morning." checked={!*night.get()}/>
            <Radio key={evening} action={evening} label="Nighttime" checked={*night.get()}/>
        </RadioGroup>
    }
}
```

## Example

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn radio_group(cx: &mut Scope<'_>) -> Node {
    let downtime = use_state(|| false);
    let production = on_press(|e| downtime.set(e, false));
    let stoppage = on_press(|e| downtime.set(e, true));
    view! {
        <RadioGroup key={22} label="Indicator">
            <Radio key={production} action={production} label="Completed" checked={!*downtime.get()}/>
            <Radio key={stoppage} action={stoppage} label="Pending" checked={*downtime.get()}/>
        </RadioGroup>
    }
}
```

## Methods

- `new` (`(U64, text, Iterable<Radio>)`) — Group key, name and options in order of navigation.
- `Radio::enabled` (`bool`) — Excludes the switched-off option from the group keyboard navigation.

### One Model of Choice

Select `checked` each Radio compared to the ID of the chosen option. When you click, enter the ID so that the indicators are updated at the same time.

### Keyboard

In DOM the group takes one position in the Tab order. The shooters move focus and choice by available options. Give the group a name, for example, "Index".

[Rust API](/api/rust/ffcrate/struct.RadioGroup.html)
