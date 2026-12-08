# FluentAvalonia → FFCrate

Library · Partial coverage

1,630 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/amwx/FluentAvalonia)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `NavigationView, ContentDialog, SettingsExpander` | `NavigationStack, Dialog, Disclosure` |
| `FluentAvaloniaTheme, SymbolIcon` | ColorRole and Typed Icon |

## Port the feature

Match NavigationView, title, InfoBar and Fluent themes with View, NavigationStack, Toast and custom hat. Save state and team roles.

### NavigationView, ContentDialog and Settings

Move the header, the content you disclose, and its status, and store the navigation and modal layer independently.

`disclosure.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn disclosure(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|event| open.update(event, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="More filters" open={*open.get()}>
            <Text text="Review the selected filters." wrap={true} />
        </Disclosure>
    }
}
```

**Check your changes**

Open the settings, change the tab and come back.

[Example reference](/components/disclosure/)

### Theme and icons

Match theme modes and icon variants. Check the overall contrast and semantic transaction names.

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

Check the theme with an active context menu.

[Example reference](/libraries/theme/)

## Verify the result

Check navigation disclosure and system scaling, return focus and theme on two hosts.

## What FFCrate supports

Use the FFCrate theme for a common interface and customize your own visual settings for the right platform.

[FFCrate documentation](/libraries/controls/) · [Primary source](https://github.com/amwx/FluentAvalonia)
