# Controls

Build forms with labeled fields, buttons, switches and searchable selection.

Platforms — macOS · Windows · Web.

`Field` puts the label, help and validation message beside an input. Store the field value in the model or component state.

Use `Select` for searchable single or multiple choice. You can draw the trigger and option rows yourself.

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Open Controls, change the field value and click Advance. Select shows search and multiple choices.

## JSX

```rust
use ffcrate::{CheckState, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let toggle = on_press(|e| done.update(e, |value| !value));
    let checked = *done.get();

    view! {
        <Column gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Verify item count" state={checked}/>
            <Checkbox key={12} action={0} label="Part of the operations are ready." state={CheckState::Mixed}/>
            <Checkbox key={13} action={0} label="Project complete" state={true} enabled={false}/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let toggle = on_press(|e| done.update(e, |value| !value));
    let checked = *done.get();

    view! {
        <Column gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Draft reviewed" state={checked}/>
            <Text text={if checked { "Ready to submit" } else { "Awaiting review" }}/>
        </Column>
    }
}
```

## Rust API

### Button and Status

- [`Button`](/api/rust/ffcrate/struct.Button.html) Size, variant, availability, loading and touch zone.
- [`ButtonGroup`](/api/rust/ffcrate/struct.ButtonGroup.html) A group of buttons with independent actions.
- [`Progress`](/api/rust/ffcrate/struct.Progress.html) Measurable scale or expectation indicator.

### Field and Choice

- [`Field`](/api/rust/ffcrate/struct.Field.html) Field with signature, hint, type of input and error.
- [`Select`](/api/rust/ffcrate/struct.Select.html) Single or multiple choice, search and own design.
- [`SelectState`](/api/rust/ffcrate/struct.SelectState.html) Select, request and open the menu.
- [`Checkbox`](/api/rust/ffcrate/struct.Checkbox.html) A flag with normal and mixed state.
- [`RadioGroup`](/api/rust/ffcrate/struct.RadioGroup.html) Mutually exclusive choice with keyboard navigation.
- [`Switch`](/api/rust/ffcrate/struct.Switch.html) - Dual-position switch.

## Limitations

- Error Description Field shows the status that the application has set. Check and storage rules are performed by your scene.
