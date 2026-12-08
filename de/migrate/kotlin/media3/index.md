# AndroidX Media3 FFCrate

Bibliothek · Teilabdeckung

3.104 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/androidx/media)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `ExoPlayer, PlayerView, MediaItem` | `ffcrate-video, inline Player, Source` |
| `MediaSessionService, TrackSelection, PiP` | MediaMetadata, subtitle_language und PiP |

## Funktion portieren

Verdünnen Sie Player, ExoPlayer-Datenquelle und MediaSession. Bewegen Sie die Oberfläche, den Wiedergabezustand und externe ffcrate-video-Befehle und verlassen Sie den Media3-Host für DRM und spezielle Quellen.

### ExoPlayer und Surface

Eine Instanz des Players wird per Taste an eine Oberfläche gekettet. PlayWhenReady, Netzwerkbereitschaft und Fehler verdünnen.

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

Zuerst spielen, dann schließen und die Eröffnung wiederholen.

### MediaSession, Untertitel und PiP

Überprüfen Sie die Verfügbarkeit der Systemsitzung des Hosts. Verschieben Sie das Caching und verfolgen Sie die Auswahl separat, wenn das Skript sie verwendet.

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

Überprüfen Sie den Sperrbildschirm, verfolgen Sie den Wechsel und kehren Sie vom PiP zurück.

## Ergebnis prüfen

Überprüfen Sie die BT/Lock-Screen-Befehle, ändern Sie die Spur, die Position und die Wiedergabe beim Schließen des Fensters.

## Was FFCrate unterstützt

FFCrate verwendet einen Host-System-Player. Media3 Datenquelle / DRM / Offline-Pipeline muss separat integriert werden.

[FFCrate-Dokumentation](/de/api/#ffcrate-video) · [Primärquelle](https://developer.android.com/media/media3)
