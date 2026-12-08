# WinUI / Windows App SDK → FFCrate

Port one WinUI window or page. Keep Windows activation and packaging with the host.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `WinUI XAML, x:Bind, ItemsRepeater` | Node, view!, line function |
| `AppWindow, Window, ExtendsContentIntoTitleBar` | WindowSpec and TitleBar |
| `AutomationPeer, FocusManager` | Node and ElementRef semantics |
| `AppInstance, protocol activation, Package identity` | `DeepLinks, host lifecycle, packaging` |

## Port the feature

Move one screen to the same input data.

### Elements, x:Bind and DataTemplate

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```xaml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            Orientation="Horizontal" Spacing="8">
  <TextBlock Text="{Binding Title}" />
  <TextBlock Text="Urgent" Visibility="{Binding BadgeVisibility}" />
</StackPanel>
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Check your changes**

Toggle the flag and keep the enclosing row identity unchanged.

### Windows, AppWindow and Title Bar

Move the position, modes, chrome and interactive zones of the cap. Match the availability of the buttons and drag and drop area.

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

Drag the window and check maximize/restore from the keyboard.

[Example reference](/libraries/desktop/)

### Roles, action and focus

Save the element's role, name, available actions, and focus. For an embedded page, separately check the transition between its tree and scene.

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

Find the field through UI Automation and perform the focus action.

[Example reference](/libraries/hooks/#api)

### Life Cycle, Activation and MSIX

Process the activation of open and closed instances. Register the protocol in the chosen delivery method and check the version of the package.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Check your changes**

Open one link for both states of the process, then check for the update.

8,662 GitHub · WinUI stars as of 2026-12-04. [Source of indicator](https://github.com/microsoft/microsoft-ui-xaml)

## Comparison with FFCrate

### Interface and OS

#### `WinUI / Windows App SDK`

WinUI 3 provides native Windows controls and Windows App SDK integration.

[Project documentation](https://learn.microsoft.com/en-us/windows/apps/winui/winui3/)

#### FFCrate

FFCrate implements a common Rust tree for macOS, Windows, iOS, Android and Web. Windows host connects window, MSIX, activation and UI Automation to the scene.

[FFCrate documentation](/libraries/desktop/)

### Supply and external activation

#### `WinUI / Windows App SDK`

The Windows App SDK provides activation mechanisms and connects them to the identity of the package.

[Project documentation](https://learn.microsoft.com/en-us/windows/apps/develop/windows-integration/integrate-sharesheet-receive)

#### FFCrate

FFCrate allows one model to execute window commands, receive deep link and receive Share Target data. System settings remain in the Windows manifest.

[FFCrate documentation](/api/#ffcrate-share)

## Record the original behavior

Find XAML islands, custom templates, AppInstance, MSIX activation, WindowId, and controls available through the UIA.

## Port the view

Move the window and basic commands to Application/Scene. For existing native surfaces, check for Embedded and event transmission from the HWND owner.

## Data and host

Keep the packet identity and data format. Move activations and Share Target along with the manifest and semantic roles of the FFCrate tree.

## Compare both versions

Run the MSIX update, open from Share Sheet, focus Narrator, different DPIs and launch a second instance.

[Project documentation](https://learn.microsoft.com/en-us/windows/apps/winui/)

## Libraries and tools

- [SQLite](/migrate/winui/sqlite/index.md)
- [sqlite-net-pcl](/migrate/winui/sqlite-net/index.md)
- [CommunityToolkit.Mvvm / Maui](/migrate/winui/community-toolkit/index.md)
- [Windows Community Toolkit](/migrate/winui/winui-community-toolkit/index.md)
- [Microsoft Edge WebView2](/migrate/winui/webview2/index.md)
