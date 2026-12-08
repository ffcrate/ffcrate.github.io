# WindowButton

Schließe, minimiere oder maximiere das Fenster aus der eigenen Titelleiste.

Die Plattformen sind macOS und Windows.

[Storybook-Steuerungen](/playground/components/window-button/) · [Eingebautes Beispiel](/playground/embed/components/window-button/)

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

## Beispiel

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

## Methoden

- `Node::window_button` ( `WindowControl → Node` ) - Wählen Sie Schließen, Falten oder Maximierungsschalten.
- `WindowSpec::custom_chrome` ( `bool` ) - Entfernt die Systemkappe zum Zusammenstellen Ihrer eigenen Tasten.

### Systemaktion

Verwenden Sie `WindowControl` für die Aktion über dem aktuellen Fenster. Legen Sie die Buttonen in der Benutzerhaut und lassen Sie zwischen ihnen eine verfügbare Bereich für den Indikator.

### Fenstermodus

Überprüfen Sie die Knoten im normalen und maximierten Fenster. Für den vollständigen User-Aktivität können Sie die entsprechende Fenster-Kommand von `Scene::update` senden.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.window_button)
