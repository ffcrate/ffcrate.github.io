# Qt Multimedia: FFCrate

SDK · Teilabdeckung

123 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/qt/qtmultimedia)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `QMediaPlayer, QVideoSink, QMediaFormat` | ffcrate-video und Player |
| `QCamera, QMediaCaptureSession` | `Camera::open/close, media capture` |

## Funktion portieren

Wählen Sie MediaPlayer, CaptureSession und Audio-Eingänge, verteilt auf ffcrate-video, ffcrate-media und ffcrate-audio. Benutzerdefinierte Codecs und D-Bus-Integration verlassen den Host.

### Video und Verkehrszustand

Überprüfen Sie die unterstützten Codecs vor dem Umschalten. Verknüpfen Sie den Spielerstatus und die Oberfläche nach ID.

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

Überprüfen Sie die nicht unterstützte Formatverarbeitung und suchen Sie.

### Kamera, Erfassung und Geräte

Verknüpfen Sie die Lebensdauer der Aufnahmesitzung mit dem Bildschirm und legen Sie die erforderlichen Formate und Berechtigungen für jeden Host fest.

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

Entziehen Sie die Berechtigung, öffnen Sie die Sitzung erneut und beenden Sie sie.

## Ergebnis prüfen

Überprüfen Sie die Berechtigungen, Fähigkeiten von Codecs, Volumen und Oberflächenwiederherstellung.

## Was FFCrate unterstützt

Der Zugriff auf Linux und Backend-Codecs von Drittanbietern wird in der freigegebenen Laufzeit von FFCrate nicht unterstützt.

[FFCrate-Dokumentation](/de/api/#ffcrate-video) · [Primärquelle](https://doc.qt.io/qt-6/qtmultimedia-index.html)
