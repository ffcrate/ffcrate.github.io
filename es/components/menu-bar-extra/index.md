# MenuBarExtra

Abre un panel de la aplicación desde la barra de menús de macOS o el área de notificación de Windows.

Las plataformas son macOS y Windows.

[Controles Storybook](/playground/components/menu-bar-extra/) · [Ejemplo incorporado](/playground/embed/components/menu-bar-extra/)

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

## Ejemplo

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

## Métodos

- `new` ( `(title, WindowSpec)` ) — El nombre de la unidad del sistema y la ventana para su contenido.
- `icon` ( `impl Into<PathBuf>` ) — El camino a una imagen AppKit o ICO para Windows .
- `Application::menu_bar_extra` ( `MenuBarExtra` ) — Registra el icono del sistema en el host nativo.

### Panel del icono del sistema

Registra `MenuBarExtra` con `menu_bar_extra`. Al pulsar el icono del sistema se abre una ventana con la escena de FFCrate que hayas definido.

### Funcionamiento tras cerrar la ventana

Los servicios `Worker` siguen activos mientras se ejecute la aplicación con su icono visible. Añade una opción de salida al menú.

[Rust API](/api/rust/ffcrate/desktop/struct.MenuBarExtra.html)
