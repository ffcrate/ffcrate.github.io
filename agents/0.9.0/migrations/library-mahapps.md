# MahApps.Metro → FFCrate

Library · Partial coverage

9,841 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/MahApps/MahApps.Metro)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `ThemeManager, Accent, DynamicResource` | Theme, ColorRole, classes |
| `MetroWindow, FlyoutsControl, DialogCoordinator` | `TitleBar, Popup, Dialog` |

## Port the feature

Transfer resource dictionary to the palette and roles. Write down MetroWindow, Flyouts and custom dialog options, then transfer them to WindowSpec and layers.

### Topics, accents and resources

Move accents and roles, check brightness and contrast regardless of the system theme.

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

Open the same panel in light and dark themes.

[Example reference](/libraries/theme/)

### MetroWindow, Flyouts and Dialogs

Match the chrome windows and the order of the layers, including the keyboard and closing.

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

Check out the move, maximize and return focus from Dialog.

[Example reference](/components/dialog/)

## Verify the result

Check the contrast of the active theme, the window with another DPI and the transition of focus to Flyout.

## What FFCrate supports

Platform-based visuals and the exact form of controls will require customization.

[FFCrate documentation](/libraries/theme/) · [Primary source](https://github.com/MahApps/MahApps.Metro)
