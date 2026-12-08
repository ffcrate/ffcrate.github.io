# Wayland / Linux desktop → FFCrate

APIs and Standards · Need to add

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `wl_surface, xdg_toplevel, configure` | Own host adapter, Windows/macOS host |
| `wl_seat, text-input, pointer` | boundary between Events and WindowCommand |

## Port the feature

Determine if you need native Linux. While you save the previous GTK/Qt/winit host or use the FFCrate Web. For the new host, install a compositor API, clipboard, IME and desktop portals.

### Surface and configure

For Wayland, leave the platform layer until the desired host appears and checks. Agreed scale, resize, and surface life cycle.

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

Experience mixed DPI and fullscreen change.

[Example reference](/libraries/desktop/)

### Input, seat and composition

Convert input events and IME requests into scene protocol. The host is responsible for drag, focus, input and release of the surface.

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

Check the keyboard layout switch and focus at the second window.

## Verify the result

Check out fractional scaling, copying, system dialog, Wayland focus, screen reader, and multiple windows.

## What FFCrate supports

FFCrate has native hosts macOS/Windows/iOS/Android. Linux requires a separate backend.

[FFCrate documentation](/libraries/desktop/) · [Primary source](https://wayland.freedesktop.org/docs/html/)
