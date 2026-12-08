# Qt Multimedia → FFCrate

SDK · Cobertura parcial

123 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/qt/qtmultimedia)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `QMediaPlayer, QVideoSink, QMediaFormat` | ffcrate-video y Jugador |
| `QCamera, QMediaCaptureSession` | `Camera::open/close, media capture` |

## Porta la función

Seleccione MediaPlayer, CaptureSession y entradas de audio, difundidas a ffcrate-video , ffcrate-media y ffcrate-audio . Los codecs personalizados y la integración D-Bus salen del host.

### Video y estado de transporte

Compruebe los codecs compatibles antes de cambiar. Enlace estado del jugador y superficie por ID.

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

Compruebe el procesamiento de formato no compatible y buscar.

### Cámara, captura y dispositivos

Enlazar la vida útil de la sesión de captura a la pantalla. Establecer los formatos y permisos necesarios para cada host.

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

Revoque el permiso, vuelva a abrir y detener la sesión.

## Comprueba el resultado

Compruebe los permisos, las capacidades de codecs, volumen y recuperación de superficie.

## Qué admite FFCrate

El acceso a los codecs de backend de Linux y de terceros no se admite en FFCrate 's tiempo de ejecución compartido.

[Documentación de FFCrate](/es/api/#ffcrate-video) · [Fuente primaria](https://doc.qt.io/qt-6/qtmultimedia-index.html)
