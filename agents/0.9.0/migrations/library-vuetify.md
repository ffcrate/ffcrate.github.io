# Vuetify → FFCrate

Library · Partial coverage

41,048 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/vuetifyjs/vuetify)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `v-container, v-row, v-col, useDisplay` | View, grid, ColorRole and viewport |
| `v-text-field, v-dialog, v-menu` | `Field, Dialog, Popup/Popover` |

## Port the feature

Recode theme roles and sizes, v-model to value and Action, v-data-table to ffcrate-table. Composite popover and menu reassemble with Layer and focus control.

### Grid, themes and breakpoint

Transfer spans and breakpoints across the workspace, take the tokens into semantic roles.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Check your changes**

Check switching from one to two columns and changing the topic.

[Example reference](/libraries/layout/)

### Fields, Dialog and VMenu

Layer opening and field value are set by state. Save explicit labels, disabled, and Escape.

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

Compare focus and closing with a click on the outside.

[Example reference](/components/dialog/)

## Verify the result

Compare field errors, keyboard navigation, sorting, and responsive density.

## What FFCrate supports

Theme generator and the Material components behave differently, and you need pictures for each theme.

[FFCrate documentation](/libraries/controls/) · [Primary source](https://vuetifyjs.com/en/)
