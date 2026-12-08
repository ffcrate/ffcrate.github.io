# video_player → FFCrate

Bibliothek · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `VideoPlayerController, VideoPlayer` | Player::open_inline und Quelle |
| `seekTo, setLooping, dispose` | `Control, PlaybackOptions, fullscreen, close` |

## Funktion portieren

Bewegen Sie die Controller-Initialisierung und den Quellzustand, den Fortschritt und den Fehler. Wählen Sie die integrierte ffcrate-video-Oberfläche aus und halten Sie sie explizit an, wenn Sie den Bildschirm schließen.

### Regler und Oberfläche

Geben Sie einem Controller eine ID, geben Sie die gleiche Oberfläche an und reagieren Sie auf den Status, bevor der Play-Button erscheint.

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

Überprüfen Sie die fehlende Quelle, Vorbereitung und Pause in der Karte.

### Suchen, Loop, Entsorgen und Vollbild

Stellen Sie die Position und den Zyklus unabhängig ein. Schließen Sie die Ressource, wenn Sie den Besitzer löschen, überprüfen Sie den PiP nur auf dem rechten Host.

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

**Änderungen überprüfen**

Drehen Sie den Bildschirm während der Wiedergabe und vergleichen Sie die Position.

## Ergebnis prüfen

Prüfen Sie, ob Sie Pufferung, Erneuerung, PiP und Quelländerung bei aktiver Wiedergabe suchen.

## Was FFCrate unterstützt

Systemdecoder, HLS und Formatunterstützung hängen vom Host ab.

[FFCrate-Dokumentation](/de/api/#ffcrate-video) · [Primärquelle](https://pub.dev/packages/video_player)
