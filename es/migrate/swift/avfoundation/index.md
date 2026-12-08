# AVFoundation → FFCrate

SDK · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `AVPlayer, AVPlayerLayer, AVPlayerItem` | `ffcrate-video, inline Player, Source` |
| `AVCaptureSession, AVCaptureDeviceInput` | Cámara, Orientación y Adaptador para Formatos Especiales |

## Porta la función

Para la cámara y reproducción, utilice ffcrate-media /video/audio. Para los filtros complejos y la exportación, deje el puente AVFoundation.

### AVPlayer y capa

Mueva el control de la fuente y el estado del jugador, seleccione la sesión de subtítulos/media de acuerdo a las capacidades del anfitrión.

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

Ir a pantalla completa y volver a la línea, verifique la posición.

### Cámara, sesión de captura y formatos

Haga la parte de inicio/parada de la pantalla visible. Verifique por separado el formato del marco y el acceso a la salida de captura.

`camera.rs`

```rust
use ffcrate::{
    media::{Barcode, BarcodeFormat, Camera, Facing},
    system::{Reply, Request},
};

fn open_preview() -> Request {
    Camera(101).open(201, Facing::Back)
}

fn scan_once() -> Request {
    Camera(101).scan(202, &[BarcodeFormat::Qr])
}

fn read_scan(reply: &Reply) -> Option<String> {
    Barcode::from_reply(reply)?
        .into_iter()
        .next()
        .map(|code| code.value)
}

fn leave_screen() -> Request {
    Camera(101).close(203)
}
```

**Verifica los cambios**

Cierre la pantalla antes del evento de la cámara y confirme el lanzamiento de la sesión.

## Comprueba el resultado

Verifique la sesión de vídeo/audio, cierre de la cámara, interrupción y disponibilidad de pistas y codecs requeridos.

## Qué admite FFCrate

El editor de línea de tiempo, las exportaciones largas y el acceso pleno al personal dependen del adaptador.

[Documentación de FFCrate](/es/api/#ffcrate-media) · [Fuente primaria](https://developer.apple.com/av-foundation/)
