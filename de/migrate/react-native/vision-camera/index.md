# VisionKamera FFCrate

Bibliothek · Teilabdeckung

9.676 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/margelo/react-native-vision-camera)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Camera, useCameraDevice, useCameraPermission` | `Camera, Facing, Request/Reply` |
| `CodeScanner, FrameProcessor, isActive` | Camera::Scan oder Native Frame Adapter |

## Funktion portieren

Vergleichen Sie die Kamera, die eingebaute Oberfläche, die Auflösung und das Scan-Format. Beginnen Sie mit der Kamera, nehmen Sie dann die Frames und übertragen Sie die Analysedaten in den entsprechenden nativen Pfad.

### Vorschau, Verblendung und Berechtigungen

Stabilisieren Sie die Kamerataste und öffnen Sie sie erst nach positiver Auflösung.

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

Entziehen Sie die Berechtigung, ändern Sie die Kamera und wiederholen Sie den Eintrag.

### Scanner und Frame Prozessoren

Übersetzen Sie die Scans in unterstützte Formate und wenden Sie einen separaten nativen Vertrag mit einem Rahmenbudget auf Ihre eigenen Rahmenprozessoren an.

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

Prüfen Sie nach dem Schließen auf ein unscharfes und korrektes Etikett und keine Ereignisse.

## Ergebnis prüfen

Überprüfen Sie die Änderung der Ausrichtung, die Verweigerung der Erlaubnis, die unterstützten Barcodes, die Veröffentlichung der Kamera und das gleichzeitige Scrollen.

## Was FFCrate unterstützt

Der Satz von Codecs, Barcodeformaten und Geräteeinstellungen hängt vom Host ab. VisionCamera Frame Processor Plugins und ML Add-ons werden separat übertragen.

[FFCrate-Dokumentation](/de/api/#ffcrate-media) · [Primärquelle](https://visioncamera.margelo.com/docs)
