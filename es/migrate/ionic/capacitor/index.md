# Capacitor → FFCrate

UI-tulkit · Necesita un adaptador

17,215 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/ionic-team/capacitor)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `registerPlugin, Plugins, requestPermissions` | Módulo OS, Solicitud/Reply |
| `addListener, capacitor.config, deep links` | `BuildProperties, host lifecycle, DeepLinks` |

## Porta la función

Desmontar los plugins para permisos, notificaciones, archivos y capacidades del sistema. Para cada uno, seleccione el paquete FFCrate o una frontera nativa estrictamente tipo y configure los manifiestos del host.

### Plugins, peticiones y permisos

Para cada plugin, migra el método, los permisos requeridos, y el comportamiento sin implementación.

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

Llame el método en el dispositivo compatible y la Web.

### Configuración, Actividad y Eventos

Enlazar la suscripción a una ventana o proceso y el evento resultante a un comando de dominio. Compruebe el vínculo profundo de arranque frío.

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

Entrega un mensaje en un comienzo frío y cálido.

## Comprueba el resultado

Repetir permiso negado, falta de capacidad, volver a primer plano e histórico vínculo profundo.

## Qué admite FFCrate

Los plugins de Capacitor y el puente WebView no funcionan en FFCrate.

[Documentación de FFCrate](/es/api/#ffcrate-system) · [Fuente primaria](https://capacitorjs.com/docs)
