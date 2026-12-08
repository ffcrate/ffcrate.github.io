# Tauri comandos / WebView → FFCrate

APIs y estándares Necesita un adaptador

113,498 GitHub · estrellas Tauri a 2026-12-04. [Fuente del indicador](https://github.com/tauri-apps/tauri)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `invoke, command, tauri::State` | equipo y servicios claros |
| `WebviewWindow, capabilities` | `WindowSpec, ffcrate-webview, system Request` |

## Porta la función

Separar la ventana, la invocación, el origen y los manipuladores del camino. Dejar una página aislada al sistema WebView y crear un protocolo de mensaje versionado.

### Invocación, Tipos de Equipo y Estado

Mantenga un conjunto estrecho de mensajes permitidos. Implemente los servicios Rust del host, y verifique la serialización WebView en la frontera.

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

Rechazar la carga útil arbitraria y realizar regularmente.

### Ventana web e interfaces de sistema

Abra la pantalla con el árbol Rust listo en el host UI. Para el resto de WebView, configure derechos y mensajes por origen.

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

Compruebe la solicitud de una operación desconocida y la ventana sin la capacidad necesaria.

## Comprueba el resultado

Comando Desconocido y WebView de clausura cuando lo solicite activamente.

## Qué admite FFCrate

Las capacidades de Tauri e invocar ABI no son importadas. Windows construir WebView2 necesita un entorno de sistema compatible.

[Documentación de FFCrate](/es/api/#ffcrate-webview) · [Fuente primaria](https://v2.tauri.app/concept/architecture/)
