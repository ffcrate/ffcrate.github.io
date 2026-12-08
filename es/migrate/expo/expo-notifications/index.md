# Notificaciones de la Expo → FFCrate

Biblioteca · Cobertura parcial

10,185,132 npm · descargas de notificaciones de expo para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-notifications)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `requestPermissionsAsync, Android channels` | ffcrate-notifications , permisos de host |
| `notification response, data.url` | Enlaces profundos y Mensajes verificados |

## Porta la función

Coincide con notificaciones locales, suscripciones, categorías de acción y rutas desde la carga útil. Para la entrega remota, seleccione el conductor de cada host y actualice las fichas en el servidor.

### Permisos y canales

Enlazar el canal, el permiso y el procesamiento de exclusión a un sistema operativo específico. Verifique las entradas de la plataforma del manifiesto.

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

En una configuración limpia, rechazar la resolución, luego comprobar la repetición.

### notificación de apertura y carga útil

Convertir la carga útil en acción de dominio. Compruebe la configuración antes de la aplicación y el proceso una vez al inicio frío.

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

Re-entregar el mismo evento y comprobar por no duplicación.

## Comprueba el resultado

Consulta la resolución, actualización de token, haz clic después de un inicio frío y reprime los dobles.

## Qué admite FFCrate

Expo Push Service y su recepción API no forman parte del FFCrate SDK . APNs y Web Push requieren una configuración del servidor.

[Documentación de FFCrate](/es/api/#ffcrate-notifications) · [Fuente primaria](https://docs.expo.dev/versions/latest/sdk/notifications/)
