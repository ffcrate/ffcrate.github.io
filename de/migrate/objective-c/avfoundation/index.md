# AVFoundation → FFCrate

SDK · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `AVPlayer, AVPlayerLayer, AVPlayerItem` | `ffcrate-video, inline Player, Source` |
| `AVCaptureSession, AVCaptureDeviceInput` | Kamera, Facing und Adapter für spezielle Formate |

## Funktion portieren

Separate AVCaptureSession, AVPlayer und Media Editing. Für Kamera und Wiedergabe verwenden Sie ffcrate-media /Video/Audio. Für komplexe Filter und Export, verlassen Sie die AVFoundation Bridge.

### AVPlayer und Layer

Bewegen Sie die Kontrolle über die Quelle und den Status des Spielers, wählen Sie die Untertitel- / Mediensitzung entsprechend den Fähigkeiten des Hosts aus.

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

Gehen Sie zum Vollbild und zurück zur Inline, überprüfen Sie die Position.

### Kamera, Aufnahmesitzung und Formate

Start/Stopp-Teil des sichtbaren Bildschirms, gesondertes Bildformat und Zugriff auf die Erfassungsausgabe.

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

**Änderungen überprüfen**

Schließen Sie den Bildschirm vor dem Kameraereignis und bestätigen Sie die Sitzungsfreigabe.

## Ergebnis prüfen

Überprüfen Sie die Video-/Audio-Sitzung, Kameraschließung, Unterbrechung und Verfügbarkeit der erforderlichen Tracks und Codecs.

## Was FFCrate unterstützt

Der Timeline-Editor, lange Exporte und der volle Zugriff auf das Personal hängen vom Adapter ab.

[FFCrate-Dokumentation](/de/api/#ffcrate-media) · [Primärquelle](https://developer.apple.com/av-foundation/)
