# Radix Primitives → FFCrate

Library · Partial coverage

19,779 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/radix-ui/primitives)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `open/onOpenChange, Portal, asChild` | `Dialog/Popover, Layer, GlobalId` |
| `FocusScope, onEscapeKeyDown, onPointerDownOutside` | Focus commands, layer rules |

## Port the feature

Transfer managed opening, triggers and containers to Dialog/Popover/Tooltip and Layer/Portal. map focus, nesting and closing outside the area.

### Controlled opening and portal

Let the opening state belong to the parent, replace the asChild attachment with a clear trigger and portal ID.

`layers.rs`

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

**Check your changes**

Transfer the editor to the portal and back, saving the value.

[Example reference](/libraries/layers/)

### Keyboard, FocusScope and DismissableLayer

Write down the order of focus, background blocking, and the rules of closing with a click from the outside for each layer.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**Check your changes**

Check Escape, Tab, Touch and return focus to the original trigger.

[Example reference](/components/dialog/)

## Verify the result

Check Escape, focus return, overlapping layers, touch and transfer one GlobalId to Portal.

## What FFCrate supports

The patterns of FFCrate component parts are different. AsChild DOM attributes and Radix CSS selectors need to be replaced.

[FFCrate documentation](/libraries/layers/) · [Primary source](https://www.radix-ui.com/primitives/docs/overview/introduction)
