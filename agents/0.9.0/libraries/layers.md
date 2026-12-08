# Overlay layers

Anchor a popup or tooltip to a control, open a modal dialog or move mounted content into a portal.

Platforms — macOS · Windows · Web.

A popup uses its anchor and the window boundaries to choose a position. A modal dialog keeps Tab inside it and restores focus on close.

Use a stable `GlobalId` to move mounted content within the same window. `Scope::render_retained` reuses the rendered subtree when its inputs compare equal.

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate-gallery
```

In Layers, pick up the blackjack, press the Move editor and check that the text and calculator are saved.

## JSX

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={8.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Inline / portal"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

## Rust API

### Overleigh

- [`Dialog`](/api/rust/ffcrate/struct.Dialog.html) Modal layer with limited focus.
- [`Popup`](/api/rust/ffcrate/struct.Popup.html) - A pop-up layer next to the anchor.
- [`Popover`](/api/rust/ffcrate/struct.Popover.html) - Tied panel with a header.
- [`Tooltip`](/api/rust/ffcrate/struct.Tooltip.html) - A tip when focusing or pointing.

### Transfer and placement

- [`Portal`](/api/rust/ffcrate/struct.Portal.html) Mount the knot in a tree or in a separate layer.
- [`GlobalId`](/api/rust/ffcrate/struct.GlobalId.html) The identity of the component between the parents of the same window.
- [`Placement`](/api/rust/ffcrate/enum.Placement.html) Preferred position of the panel relative to the anchor.
- [`Scope::render_retained`](/api/rust/ffcrate/hooks/struct.Scope.html#method.render_retained) Keeps the calculated view at suitable inputs.

## Limitations

- One GlobalId corresponds to one active copy in the window. When transferring, keep the nod type and clear keys.
