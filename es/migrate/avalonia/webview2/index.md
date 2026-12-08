# Microsoft Edge WebView2 → FFCrate

SDK · Necesita un adaptador

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `CoreWebView2, Source, NavigationStarting` | `ffcrate-webview, allowlist origin` |
| `WebMessageReceived, PostWebMessageAsJson` | WebView Bridge y Payload tipod |

## Porta la función

Transfiera FFI a WebView2, origen, scripts inyectados y esquema de mensajes a la capa de esquema de aplicación. Cuando esté incrustado en FFCrate, active la función de plataforma apropiada.

### Páginas y origen incorporados

Compruebe la configuración de WebView2 y disponibilidad de tiempo de ejecución en Windows . Especifique las direcciones válidas dentro de la pestaña.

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

Compare la dirección autorizada, la dirección desconocida y la falta de componente.

### Mensajes y equipos nativos

Guardar la verificación de origen del mensaje antes de decodificar. Agregue el fracaso de la solicitud desconocida al conjunto de acciones tipodas.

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

Rechazar el evento desde el origen de otra persona y enviar una respuesta del personal a la UI.

## Comprueba el resultado

Echa un vistazo al nuevo perfil de usuario, URL de la lista, postes de origen cruzado, y no maneje el tiempo de ejecución.

## Qué admite FFCrate

WebView2 utiliza el entorno del sistema en Windows. Un navegador completo no está incluido en el binario FFCrate.

[Documentación de FFCrate](/es/api/#ffcrate-webview) · [Fuente primaria](https://learn.microsoft.com/en-us/microsoft-edge/webview2/)
