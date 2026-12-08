# Host de escritorio

Abre ventanas nativas con una barra de título propia y muestra controles en la barra de menús o en el área de notificación.

Plataformas — macOS · Windows .

Los entornos AppKit y Win32 abren varias ventanas, seleccionan archivos con diálogos del sistema, leen el portapapeles y registran fuentes propias.

`MenuBarExtra` abre un panel FFCrate en la barra de menús o el área de notificación. Un `Worker` puede seguir si se cierran todas las ventanas.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-gallery
```

En Desktop, abre la segunda ventana, vea el menú de contexto y el modo de pantalla completa.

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

### Host y ventanas

- [`Application`](/api/rust/ffcrate/desktop/struct.Application.html) Comienza y mantiene ventanas y comandos nativos.
- [`WindowSpec`](/api/rust/ffcrate/struct.WindowSpec.html) Especifica la ruta, el tamaño y el diseño de la ventana.
- [`WindowCommand`](/api/rust/ffcrate/enum.WindowCommand.html) Sistema de aplicación comandos y ventanas.
- [`WindowControl`](/api/rust/ffcrate/enum.WindowControl.html) - La acción del botón de diseño del sistema.

### Servicios del sistema

- [`MenuBarExtra`](/api/rust/ffcrate/desktop/struct.MenuBarExtra.html) - Elemento de estado y panel pop-up.
- [`Worker`](/api/rust/ffcrate/desktop/struct.Worker.html) - Trabajos periódicos de fondo.
- Ajustes del sistema [`FileDialog`](/api/rust/ffcrate/struct.FileDialog.html) para la selección de archivos.

## Limitaciones

- Los equipos AppKit y Win32 cumplen con el host nativo. geometría y la configuración Scene se pueden ver previamente en el recorrido Canvas.
