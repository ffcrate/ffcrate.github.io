# WinUI / Windows App SDK → FFCrate

SDK · Needs an adapter

8,662 GitHub · WinUI stars as of 2026-12-04. [Source of indicator](https://github.com/microsoft/microsoft-ui-xaml)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `AppWindow, TitleBar, DesktopWindowXamlSource` | WindowSpec and TitleBar |
| `DependencyProperty, AutomationPeer` | Node, Properties and Semantic Actions |

## Port the feature

Move the necessary XAML controls and handlers to Scene. Save AppInstance, MSIX, notifications and platform HWND integrations in common binding.

### Window and chrome

Transfer drag region and window commands. XAML Islands with your own input save a separate native surface.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Check your changes**

Check drag and drop and zoom between displays.

[Example reference](/libraries/desktop/)

### Control and AutomationPeer

Specify the name, role, and appropriate command of the FFCrate. Compulsory focus area operations are performed via ElementRef.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Check your changes**

Check the Narrator and focus after removing the item.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check Share Target and Deep Link at Cold Start, Narrator, DPI, Full Screen Mode.

## What FFCrate supports

Windows system APIs use host bandaging. WinUI controls and XAML islands are not imported.

[FFCrate documentation](/libraries/desktop/) · [Primary source](https://learn.microsoft.com/en-us/windows/apps/winui/)
