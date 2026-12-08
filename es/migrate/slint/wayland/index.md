# Wayland / Linux escritorio → FFCrate

APIs y estándares · Necesidad de añadir

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `wl_surface, xdg_toplevel, configure` | Adaptador de host propio, Windows / macOS host |
| `wl_seat, text-input, pointer` | frontera entre Eventos y VentanaComandancia |

## Porta la función

Determinar si necesita Linux nativa. Mientras guarda el host GTK/Qt/winit anterior o utiliza la FFCrate Web. Para el nuevo host, instale un compositor API, portapapeles, IME y portales de escritorio.

### Superficie y configuración

Para Wayland, deje la capa de plataforma hasta que aparezca el host deseado y compruebe. Escala acordada, tamaño y ciclo de vida superficial.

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

**Verifica los cambios**

Experiencia DPI mixto y cambio de pantalla completa.

[Referencia del ejemplo](/es/libraries/desktop/)

### Entrada, asiento y composición

Convertir eventos de entrada y solicitudes de IME en protocolo de escena. El host es responsable de la arrastre, el enfoque, la entrada y la liberación de la superficie.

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

**Verifica los cambios**

Compruebe el interruptor de diseño del teclado y el enfoque en la segunda ventana.

## Comprueba el resultado

Echa un vistazo al escalado fraccional, copiado, diálogo del sistema, enfoque Wayland, lector de pantalla, y múltiples ventanas.

## Qué admite FFCrate

FFCrate tiene anfitriones nativos macOS / Windows / iOS / Android . Linux requiere un backend separado.

[Documentación de FFCrate](/es/libraries/desktop/) · [Fuente primaria](https://wayland.freedesktop.org/docs/html/)
