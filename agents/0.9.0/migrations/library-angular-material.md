# Angular Material / CDK → FFCrate

Library · Partial coverage

25,053 GitHub · Material and CDK stars at 2026-12-04. [Source of indicator](https://github.com/angular/components)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `MatFormField, MatSelect, MatTable` | `Field, Select, ffcrate-table` |
| `Overlay, FocusMonitor, MatDialog` | Popup/Popover, Dialog and Focus Teams |

## Port the feature

Redescribe form fields, overlay/portal, menu, tab, and virtual scrolling. For CDK table and DragDrop, check ffcrate-table and ffcrate-dnd. Highlight tokens and density in the theme layer.

### Form field, select and table

Move the label, the hint, the filter and the selection. For a table, set the column model and the types separately.

`select.rs`

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, hooks::Scope, view};

fn select(cx: &mut Scope<'_>) -> Node {
    let key = cx.action("lines");
    let options = [
        SelectOption::new(1, "Design"),
        SelectOption::new(2, "Research"),
        SelectOption::new(3, "Writing"),
    ];
    let picker = Select::new(key, cx.action("choose"), "Category", &options).searchable(true);
    // The picker routes every event kind to the same action ID.
    for kind in [
        ActionKind::Press,
        ActionKind::Change,
        ActionKind::ItemPress,
        ActionKind::Key,
    ] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

**Check your changes**

Select the option from the keyboard and check the error description.

[Example reference](/components/select/)

### CDK Overlay, a11y and focus

Replace the portal outlet with a layer boundary and a focus. Coordinate Escape, background and return to the trigger.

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

Check out the Tab, Escape and two nested layers.

[Example reference](/components/dialog/)

## Verify the result

Check focus and Escape in overlay, label/error ligaments, drag and drop validation when stored.

## What FFCrate supports

CDK has headless primitives with their own specifics, and each complex combination is a separate story.

[FFCrate documentation](/libraries/layers/) · [Primary source](https://material.angular.dev/)
