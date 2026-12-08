# libadwaita → FFCrate

Library · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `AdwPreferencesPage, AdwNavigationView, AlertDialog` | `View, NavigationStack, Dialog` |
| `AdwStyleManager, color-scheme` | ColorRole, Theme and Host Mode |

## Port the feature

Transfer preferences rows, navigation split and offline state to typed controls and adaptive View. Save the usual theme change and keyboard shortcuts.

### Panels and dialogues

Convert the settings to sections and keep the order of the keyboard. For adaptive stack, measure the size of the working window.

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

Check Back from Settings and Escape in confirmation.

[Example reference](/components/dialog/)

### Topics and System Preferences

Transfer tokens and state semantics. System preference is applied at the host level, and local variations are applied in the tree.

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

Change the topic during an open dialogue.

[Example reference](/libraries/theme/)

## Verify the result

Check the narrow and wide window, return from details and focus assistive technologies.

## What FFCrate supports

GNOME appearance and specific libadwaita widgets require own design or GTK preservation.

[FFCrate documentation](/libraries/controls/) · [Primary source](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/)
