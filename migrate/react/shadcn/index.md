# shadcn/ui → FFCrate

Library · Partial coverage

129,902 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/shadcn-ui/ui)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `components.json, CSS variables, cva` | Theme, ColorRole, component parameters |
| `Button, Dialog, DropdownMenu, Sheet` | `Button, Dialog, ContextMenu, BottomSheet` |

## Port the feature

Go through the generated source code in your project. Bring the design tokens to roles, variants to the Button/View settings. Dialog and Dropdown from your components.

### Generated Sources and Tokens

Read the original components inside the application. Variants computed through cva, pass on attributes and your own Rust functions.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Check your changes**

Compare visual variants and disabling states in both themes.

[Example reference](/libraries/theme/)

### Manual replacement of components

Collect the same set of FFCrate nodes and check the handlers, and the third-party registry no longer reads the new code.

`bottom_sheet.rs`

```rust
use ffcrate::{GlobalId, Node, hooks::Scope, view};

fn bottom_sheet(cx: &mut Scope<'_>) -> Node {
    use ffcrate_bottom_sheet::{BottomSheet, Detent, State};
    let id = GlobalId::new(214_510);
    let sheet = BottomSheet::new(
        id,
        214_511,
        "Project filters",
        &[
            Detent::Points(175.0),
            Detent::Fraction(0.58),
            Detent::Fraction(0.94),
        ],
    );
    let state = State::load(cx.model(), cx.window(), id);
    let (size, insets) = super::geometry(cx.model(), cx.window());
    let panel = sheet.render(
        state,
        size,
        insets,
        Some(sheet.close_button("Close")),
        [view! { <Text text="Filter projects" /> }],
        None,
    );
    view! {
        <View gap={10.0}>
            <Button key={214_521} action={sheet.open_action()} label="Open sheet" />
            {panel}
        </View>
    }
}
```

**Check your changes**

Check the opening, interaction with the keyboard and closing of the layer.

[Example reference](/components/bottom-sheet/)

## Verify the result

Check the state of the keyboard, the contrast of both themes and the table on a small mobile screen.

## What FFCrate supports

Packet registry and automatic import of UI components are not portable.

[FFCrate documentation](/libraries/theme/) · [Primary source](https://ui.shadcn.com/docs)
