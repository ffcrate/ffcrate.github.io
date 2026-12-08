# MenuBarExtra

Öffne ein App-Panel aus der macOS-Menüleiste oder dem Windows-Infobereich.

Die Plattformen sind macOS und Windows.

[Storybook-Steuerungen](/playground/components/menu-bar-extra/) · [Eingebautes Beispiel](/playground/embed/components/menu-bar-extra/)

## JSX

```rust
use ffcrate::{Node, WindowSpec, component, desktop::Application, desktop::MenuBarExtra, hooks::ComponentScene, hooks::Scope, view};

#[component]
fn status(_cx: &mut Scope<'_>) -> Node {
    view! { <Text text="Project Atlas is active"/> }
}

fn run() -> Result<(), String> {
    let panel = WindowSpec::new("state", "status", 230, 100);
    Application::new(ComponentScene::new(49, status))
        .menu_bar_extra(MenuBarExtra::new("Line status", panel))
        .run(WindowSpec::new("Activity", "main", 480, 320))
}
```

## Beispiel

```rust
use super::{example_parameter, store_key};
use ffcrate::{Align, ButtonVariant, ColorRole, GlobalId, Node, component, hooks::Scope, view};

#[component]
fn menu_bar_extra(cx: &mut Scope<'_>) -> Node {
    let open = knob(cx, "menu-bar-extra", "status-open") == "on";
    let toggle = on_press(|e| {
        let open =
            example_parameter(e.model, e.action.window, "menu-bar-extra", "status-open") == "on";
        e.model.set(
            store_key(e.action.window, "menu-bar-extra", "status-open"),
            if open { ":off" } else { ":on" },
        );
    });
    let bar = view! {
        <Row align={Align::Center} gap={6.0} padding={8.0} radius={8.0} background_role={ColorRole::Control}>
            <Text text="Status panel"/>
            <Spacer flex={1.0}/>
            <Button key={toggle} action={toggle} label="Project Atlas" variant={ButtonVariant::Ghost}
                    leading={Node::spacer().width(8.0).height(8.0).radius(4.0).background_role(ColorRole::Positive)}/>
        </Row>
    };
    let panel = open.then(|| view! {
        <Popover id={GlobalId::new(40)} anchor={toggle} label="Status panel" on_dismiss={toggle}>
            <Column gap={8.0}>
                <Text text="Project Atlas is active"/>
                <Button key={43} action={toggle} label="Hide"/>
            </Column>
        </Popover>
    });
    view! { <View>{bar}{panel}</View> }
}
```

## Methoden

- `new` ( `(title, WindowSpec)` ) - Der Name der Systemeinheit und das Fenster für seinen Inhalt.
- `icon` ( `impl Into<PathBuf>`) - Der Pfad zu einem AppKit- oder ICO-Bild für Windows.
- `Application::menu_bar_extra` ( `MenuBarExtra` ) - Registriert das Systemsymbol im nativen Host.

### Panel des Systemsymbols

Registrieren Sie `MenuBarExtra` mit `menu_bar_extra`. Ein Klick auf das Systemsymbol öffnet ein Fenster mit der gewählten FFCrate-Szene.

### Weiterbetrieb nach Schließen des Fensters

`Worker`-Dienste laufen weiter, solange die Anwendung mit dem Systemsymbol aktiv ist. Fügen Sie einen Menüpunkt zum Beenden der Anwendung hinzu.

[Rust API](/api/rust/ffcrate/desktop/struct.MenuBarExtra.html)
