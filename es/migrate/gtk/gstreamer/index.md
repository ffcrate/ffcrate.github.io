# GStreamer → FFCrate

Biblioteca · Necesita un adaptador

3,381 GitHub · GStreamer estrellas de espejo a 2026-12-04. [Fuente del indicador](https://github.com/GStreamer/gstreamer)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `uridecodebin, appsink, video sink` | ffcrate-video para la reproducción o el puerto de GStreamer |
| `GstBus, EOS, pipeline state` | Acción, resultado, evento cercano y anfitrión |

## Porta la función

Destacar los requisitos para la fuente, decodificación, transformación y procesamiento de flujo. Utilice ffcrate-video para jugar, y dejar tuberías complejas en el servicio anfitrión.

### Pipeline, fregaderos y vídeo incrustado

Para la reproducción normal, especifique Fuente e ID. Deje sus oleoductos con el procesamiento del marco en un adaptador nativo especializado.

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

Compare el error de apertura y decodificador de archivos.

### Autobús, EOS y limpieza

Traducir los estados de carga/juego/error y la señal de terminación. Procesar el mensaje utilizando el ID de un recurso que todavía está activo.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Verifica los cambios**

Cierre el video antes de procesar EOS y abra otro.

## Comprueba el resultado

Compruebe el cambio de posición, errores fuente, liberación de recursos y recuperación de la red.

## Qué admite FFCrate

FFCrate proporciona la superficie y las operaciones del reproductor. Conecte los decodificadores del usuario a través de un adaptador separado.

[Documentación de FFCrate](/es/api/#ffcrate-video) · [Fuente primaria](https://gstreamer.freedesktop.org/documentation/)
