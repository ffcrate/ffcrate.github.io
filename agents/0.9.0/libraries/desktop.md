# Desktop host

Open native windows, provide a custom title bar and show controls in the menu bar or notification area.

Platforms — macOS · Windows.

The AppKit and Win32 hosts can open multiple windows, choose files through OS dialogs, read the clipboard and register custom fonts.

`MenuBarExtra` opens an FFCrate panel from the system menu bar or notification area. A `Worker` can continue while all app windows are closed.

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate-gallery
```

In the Desktop, open the second window, check the context menu and full screen mode.

## JSX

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

## Usage

```rust
use ffcrate::{ColorRole, GlobalId, Node, WindowSpec, component, hooks::Scope, view};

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
        <Column background_role={ColorRole::Surface} padding={9.0}>
            <Button key={toggle} action={toggle} label="WindowSpec preview"/>
            {window}
        </Column>
    }
}
```

## Rust API

### Host and Window

- [`Application`](/api/rust/ffcrate/desktop/struct.Application.html) Starts and maintains native windows and commands.
- [`WindowSpec`](/api/rust/ffcrate/struct.WindowSpec.html) Specifies the route, size and design of the window.
- [`WindowCommand`](/api/rust/ffcrate/enum.WindowCommand.html) Application system commands and windows.
- [`WindowControl`](/api/rust/ffcrate/enum.WindowControl.html) - The action of the system design button.

### System services

- [`MenuBarExtra`](/api/rust/ffcrate/desktop/struct.MenuBarExtra.html) - Status element and pop-up panel.
- [`Worker`](/api/rust/ffcrate/desktop/struct.Worker.html) - Background periodic work.
- [`FileDialog`](/api/rust/ffcrate/struct.FileDialog.html) System settings for file selection.

## Limitations

- Commands AppKit and Win32 perform native host. Geometry and layout Scene can be viewed in advance in the Canvas-preview.
