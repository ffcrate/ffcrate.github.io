# UIKit → FFCrate

SDK · Necesita un adaptador

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `UIViewController, UITableView, UIStackView` | `Scene, View, FlashList` |
| `addChild, delegate, safeAreaInsets` | Embedded, viewport, messages |

## Porta la función

Seleccione una pantalla debajo de un UIViewController. Ahorre navegación de los padres, gestor de teclado y derechos. La superficie FFCrate se conecta a través de la implementación Embedded y Canvas, los delegados asignan eventos.

### UIViewController y List

Retire la responsabilidad del controlador por los datos y la entrada. Mueva la tabla por segmentos estables y altura de fila.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Verifica los cambios**

Abre la lista con alturas mixtas, cambia el tipo dinámico.

[Referencia del ejemplo](/es/components/flash-list/)

### Delegado, Delegado y Área segura

Guardar UIKit como el padre de la escena. Pase el área segura y las dimensiones una vez, y los respaldos a través de un protocolo conocido.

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

Compruebe el giro, el teclado y el cierre del contenedor.

## Comprueba el resultado

Compare el ciclo de vida con el despido, la hoja, la rotación y el interruptor de tareas, VoiceOver y los gestos nativos.

## Qué admite FFCrate

No hay envoltorio automático UIViewController listo para cualquier proyecto. La integración UIKit API es guardada por el adaptador de aplicación.

[Documentación de FFCrate](/es/api/#ffcrate-brownfield) · [Fuente primaria](https://developer.apple.com/documentation/uikit)
