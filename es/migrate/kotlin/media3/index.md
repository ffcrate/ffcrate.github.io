# AndroidX Media3 → FFCrate

Biblioteca · Cobertura parcial

3,104 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/androidx/media)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `ExoPlayer, PlayerView, MediaItem` | `ffcrate-video, inline Player, Source` |
| `MediaSessionService, TrackSelection, PiP` | MediaMetadata, subtitle_language y PiP |

## Porta la función

Dilute Player, ExoPlayer datasource, y MediaSession. Mueva la superficie, el estado de juego y los comandos ffcrate-video externos, y deje el host Media3 para DRM y fuentes especiales.

### ExoPlayer y Surface

Una instancia de Player está encadenada a una superficie por llave. Diluir el juegoCuandoListo, la preparación de la red y el error.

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

Primera jugada, luego cierra y repite la apertura.

### MediaSession, Subtitles and PiP

Compruebe la disponibilidad de la sesión del sistema de host. Mover caching y seguimiento de selección por separado si el script los utiliza.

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

Compruebe la pantalla de bloqueo, el cambio de pista y el regreso de la PiP.

## Comprueba el resultado

Comprueba los comandos BT/lock-screen, cambia de pista, posición y reproducción al cerrar la ventana.

## Qué admite FFCrate

FFCrate utiliza un reproductor del sistema anfitrión. Media3 datasource/DRM/offline pipeline needs to be integrated separately.

[Documentación de FFCrate](/es/api/#ffcrate-video) · [Fuente primaria](https://developer.android.com/media/media3)
