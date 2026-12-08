# AppKit → FFCrate

SDK · Necesita un adaptador

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `NSWindow, NSWindowController, NSMenu` | `WindowSpec, TitleBar, ContextMenu` |
| `target/action, becomeFirstResponder` | Acción de eventos, ElementRef |

## Porta la función

Guardar la pestaña, NSWindow, y los menús al host primero.Describir el Nodo. Cadena del contestador y transferir los comandos del sistema a Application/WindowCommand después de comprobar.

### Ventana, barra de herramientas y menú

Descomponga el cromo de AppKit y el contenido. Compruebe el menú nativo, el modelo de activación y la multiventana.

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

Mover el foco entre las ventanas y llamar el comando desde el menú contextual.

[Referencia del ejemplo](/es/libraries/desktop/)

### Cadena de respuesta y respuesta de emergencia

Enlace de las acciones de copiado a la ventana. Focus delegue el host a la clave del nodo.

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

**Verifica los cambios**

Después de que la ventana del niño se cierre, el foco vuelve a la ventana del padre.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Echa un vistazo Atajos Cmd, tipos de arrastrar, múltiples pantallas DPI y cierre de ventana con diálogo sistema activo.

## Qué admite FFCrate

Los enlaces NSView de terceros, el flujo de trabajo de documentos y AppKit requieren una unión.

[Documentación de FFCrate](/es/libraries/desktop/) · [Fuente primaria](https://developer.apple.com/documentation/appkit)
