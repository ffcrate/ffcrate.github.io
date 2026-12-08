# Expo AuthSession → FFCrate

Biblioteca · Se puede mover

2,826,838 npm · descargas de la exposición-auth-session para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-auth-session)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `useAuthRequest, makeRedirectUri` | Sessions::begin , Cliente, URL registrada |
| `promptAsync result, code verifier, redirect` | `Sessions::complete, Completion, exchange_form` |

## Porta la función

Intercambio de llamada y código en el backend existente, configure redirección URI, PKCE y estado en la ffcrate-auth-session, registre el enlace profundo y los retornos persistentes de una sola instantánea.

### Solicitar configuración y navegador

Establece el cliente de redirección URI y OAuth por separado para la plataforma. Ejecute la sesión del navegador como una capacidad del sistema.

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

Compruebe las URL en los hosts de destino y cancelar el login del usuario.

### State, PKCE and Cold Return

Comprueba la sesión inicial y la vida útil, intercambia el código por separado, y guarda el callback procesado como ya consumido.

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

Repita el callback, compare el estado equivocado y el tiempo de vida vencido.

## Comprueba el resultado

Compruebe la cancelación, estado incorrecto, volver a repetir la llamada después de reiniciar y correcto enrutamiento desde el navegador.

## Qué admite FFCrate

El proveedor y el intercambio del código para la ficha permanecen bajo el contrato de solicitud.

[Documentación de FFCrate](/es/api/#ffcrate-auth-session) · [Fuente primaria](https://docs.expo.dev/versions/latest/sdk/auth-session/)
