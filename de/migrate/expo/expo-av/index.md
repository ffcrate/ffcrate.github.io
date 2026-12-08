# Expo Audio / Expo Video → FFCrate

Bibliothek · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `useVideoPlayer, VideoView, replace` | `ffcrate-video, Player::open_inline, close` |
| `useAudioPlayer, media controls, subtitles` | `ffcrate-audio, ffcrate-video, MediaMetadata` |

## Funktion portieren

Verdünnen Sie Audio-, Video- und Mediensitzungspolitik. Verwenden Sie ffcrate-audio für Sound und ffcrate-video für Oberfläche, Position, Untertitel und Befehle. Testen Sie die Hintergrundmodi separat.

### Eingebauter Player und Closing

Der Spieler benötigt eine permanente ID und den richtigen Oberflächenbesitzer, also behalten Sie Ihre Position für Vollbild- und Rückübergänge.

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

Beginnen Sie zu spielen, gehen Sie zum Vollbild und gehen Sie zurück zur Karte.

### Sound, Media Session und Untertitel

Verteilen Sie Audio und Video in Pakete, fügen Sie nur die gewünschten Funktionen hinzu. Media Session und PiP verbinden sich nach dem Überprüfen des Hosts API .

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

Überprüfen Sie die Sperrbildschirmpause und keine Funktion auf dem nicht unterstützten Betriebssystem.

## Ergebnis prüfen

Starten Sie den Bildschirm mit aktivem Audio neu, überprüfen Sie Medienschlüssel, PiP, Untertitel, Anrufunterbrechung und nicht unterstützte Antworten.

## Was FFCrate unterstützt

Die Unterstützung für PiP, DRM, Pufferung und Formate hängt vom Host und der Quelle ab.

[FFCrate-Dokumentation](/de/api/#ffcrate-video) · [Primärquelle](https://docs.expo.dev/versions/latest/sdk/video/)
