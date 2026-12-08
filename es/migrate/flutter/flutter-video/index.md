# video_player → FFCrate

Biblioteca · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `VideoPlayerController, VideoPlayer` | Player::open_inline y Fuente |
| `seekTo, setLooping, dispose` | `Control, PlaybackOptions, fullscreen, close` |

## Porta la función

Mueva la inicialización del controlador y el estado fuente, progreso y error. Seleccione la superficie ffcrate-video incorporada y detenga explícitamente cuando cierre la pantalla.

### Controlador y superficie

Dar un controlador una identificación, dar la misma superficie, responder al estado antes de que aparezca el botón de juego.

`video.rs`

```rust
#[cfg(feature = "video")]
use ffcrate::{
    system::{Request, Source},
    video::{Control, PlaybackOptions, Player},
};

#[cfg(feature = "video")]
fn play_inline(source: &Source) -> Request {
    Player::new(40).open_inline(41, source, PlaybackOptions::default())
}

#[cfg(feature = "video")]
fn pause() -> Request {
    Player::new(40).control(42, Control::Pause)
}

#[cfg(feature = "video")]
fn close() -> Request {
    Player::new(40).close(43)
}
```

**Verifica los cambios**

Compruebe la fuente desaparecida, preparación y pausa en la tarjeta.

### Busca, bucle, deshacerse y pantalla completa

Fijar de forma independiente la posición y el ciclo. Cerrar el recurso cuando se elimina el propietario, verifique el PiP sólo en el host adecuado.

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

Gire la pantalla durante la reproducción y compare la posición.

## Comprueba el resultado

Consultar búsqueda de amortiguación, renovación, PiP y cambio de fuente en la reproducción activa.

## Qué admite FFCrate

Los decodificadores de sistema, HLS y soporte de formato dependen del host.

[Documentación de FFCrate](/es/api/#ffcrate-video) · [Fuente primaria](https://pub.dev/packages/video_player)
