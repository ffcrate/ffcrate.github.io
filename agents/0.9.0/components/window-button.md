# WindowButton

Close, minimize or toggle maximize from a custom title bar.

The platforms are macOS and Windows.

[Storybook Controls](/playground/components/window-button/) · [Built-in example](/playground/embed/components/window-button/)

## JSX

```rust
use ffcrate::{Node, WindowControl, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row gap={8.0}>
            <WindowButton control={WindowControl::Minimize} accessible_name="Minimize"/>
            <Text text="Work window"/>
        </Row>
    }
}
```

## Example

```rust
use ffcrate::{Align, ColorRole, Node, WindowControl, component, hooks::Scope, view};

#[component]
fn window_button(cx: &mut Scope<'_>) -> Node {
    let restore = on_press(|e| restore_window(e, "window-button"));
    let bar = view! {
        <Row align={Align::Center} height={35.0} gap={9.0}
             padding_xy={(10.0, 0.0)} background_role={ColorRole::Control}>
            <WindowButton control={WindowControl::Close} accessible_name="Close"/>
            <WindowButton control={WindowControl::Minimize} accessible_name="Minimize"/>
            <WindowButton control={WindowControl::ToggleMaximized} accessible_name="size of window"/>
            <Text text="Project Atlas"/>
        </Row>
    };
    preview_window(
        bar,
        knob(cx, "window-button", "window-mode"),
        restore,
        0.0,
        0.0,
    )
}

fn preview_window(bar: Node, mode: &str, restore: u64, x: f32, y: f32) -> Node {
    if mode == "minimized" || mode == "closed" {
        let status = if mode == "closed" {
            "The window closed"
        } else {
            "The window turned"
        };
        return view! {
            <Column align={Align::Center} gap={9.0}>
                <Text text={status}/>
                <Button key={restore} action={restore} label="Open the window"/>
            </Column>
        };
    }
    if mode == "maximized" {
        view! {
            <Column gap={6.0} radius={11.0} border_role={ColorRole::Border}
                    background_role={ColorRole::Surface} height={142.0}>
                {bar}
                <Text text="The window opened" padding={13.0}/>
            </Column>
        }
    } else {
        view! {
            <Column align={Align::Center}>
                <Column gap={6.0} radius={11.0} border_role={ColorRole::Border}
                        background_role={ColorRole::Surface} translate={(x, y)}>
                    {bar}
                    <Text text="Working area" padding={13.0}/>
                </Column>
            </Column>
        }
    }
}
```

## Methods

- `Node::window_button` (`WindowControl → Node`) — Selects closing, folding or maximization switching.
- `WindowSpec::custom_chrome` (`bool`) — Removes the system cap for assembling your own buttons.

### System action

Use `WindowControl` to act over the current window. Place the buttons in the user hat and leave between them a available area for the indicator.

### Window mode

Check the buttons in the ordinary and maximized window. For full-screen user action, you can send the corresponding window command from `Scene::update`.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.window_button)
