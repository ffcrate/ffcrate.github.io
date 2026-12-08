# permiso_handler → FFCrate

Biblioteca · Cobertura parcial

2,174 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/Baseflow/flutter-permission-handler)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Permission.status, request, permanentlyDenied` | Resultados y capacidades seleccionados |
| `openAppSettings, manifest keys` | BuildProperties y actualización de estado anfitrión |

## Porta la función

Compare los tipos de permisos con imágenes y solicitudes a través del paquete del sistema FFCrate. Ponga la justificación y los textos de declaración en los ajustes de cada aplicación.

### Estado, verificación e investigación

Distinguir entre resolución, disponibilidad de operación y la necesidad de acción en la configuración del sistema operativo. El estado de host se combina con la interfaz.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Verifica los cambios**

Simulate negó, no está disponible, y repetidas solicitudes.

### Manifiesto y regreso de la configuración

Revise las declaraciones obligatorias y vuelva a leer el estado cuando regrese. Retire la observación cuando elimine la pantalla.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Verifica los cambios**

Cambiar la resolución en la configuración y volver al formulario.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Verifique la primera solicitud, desactivación, acceso restringido y reingreso después de cambiar el permiso en la configuración.

## Qué admite FFCrate

Los derechos dependen de la versión host y OS. Compruebe que el sistema se manifiesta que necesita.

[Documentación de FFCrate](/es/api/#ffcrate-system) · [Fuente primaria](https://pub.dev/packages/permission_handler)
