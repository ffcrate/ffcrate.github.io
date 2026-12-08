# Expo Audio / Expo Video → FFCrate

Biblioteca · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `useVideoPlayer, VideoView, replace` | `ffcrate-video, Player::open_inline, close` |
| `useAudioPlayer, media controls, subtitles` | `ffcrate-audio, ffcrate-video, MediaMetadata` |

## Porta la función

Diluir la política de audio, video y media sesión. Utilizar ffcrate-audio para sonido y ffcrate-video para superficie, posición, subtítulos y comandos.

### Jugador incorporado y cierre

El jugador necesita un ID permanente y el propietario de la superficie correcto, así que mantenga su posición para las transiciones de pantalla completa y posterior.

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

Comience a jugar, vaya a pantalla completa y vuelva a la tarjeta.

### Sound, media session and subtitles

Difundir audio y vídeo en paquetes, añadir sólo las características deseadas. Media session y PiP conectar después de comprobar el host API .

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

Compruebe la pausa de pantalla de bloqueo y ninguna función en el sistema operativo no compatible.

## Comprueba el resultado

Reinicie la pantalla con audio activo, verifique las teclas de los medios, PiP, subtítulos, interrupción de llamadas y respuestas sin soporte.

## Qué admite FFCrate

El soporte para PiP, DRM, buffering y formatos depende del host y fuente.

[Documentación de FFCrate](/es/api/#ffcrate-video) · [Fuente primaria](https://docs.expo.dev/versions/latest/sdk/video/)
