# GStreamer → FFCrate

Bibliothek · Benötigt einen Adapter

381 GitHub · GStreamer Spiegelsterne bei 2026-12-04. [Indikatorquelle](https://github.com/GStreamer/gstreamer)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `uridecodebin, appsink, video sink` | ffcrate-video für Wiedergabe oder GStreamer-Port |
| `GstBus, EOS, pipeline state` | Aktion, Ergebnis, Close und Host Event |

## Funktion portieren

Heben Sie die Anforderungen an Quelle, Dekodierung, Transformation und Flussverarbeitung hervor: Verwenden Sie ffcrate-video zum Abspielen und lassen Sie komplexe Pipelines im Host-Service.

### Pipeline, Senken und eingebettetes Video

Für die normale Wiedergabe geben Sie Quelle und ID an. Lassen Sie Ihre Pipelines mit Frame-Verarbeitung in einem spezialisierten nativen Adapter.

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

**Änderungen überprüfen**

Vergleichen Sie Dateiöffnung und Decoderfehler.

### Bus, EOS und Cleanup

Übersetzen Sie die Lade-/Spiel-/Fehlerzustände und das Terminierungssignal: Verarbeiten Sie die Nachricht mit der ID einer noch aktiven Ressource.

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

**Änderungen überprüfen**

Schließen Sie das Video vor der EOS-Verarbeitung und öffnen Sie ein anderes.

## Ergebnis prüfen

Überprüfen Sie auf Positionsänderung, Quellfehler, Ressourcenfreigabe und Netzwerkwiederherstellung.

## Was FFCrate unterstützt

FFCrate stellt die Oberfläche und die Bedienung des Players zur Verfügung. Verbinden Sie die Benutzer-Decoder über einen separaten Adapter.

[FFCrate-Dokumentation](/de/api/#ffcrate-video) · [Primärquelle](https://gstreamer.freedesktop.org/documentation/)
