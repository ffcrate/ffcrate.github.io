# Expo Kamera FFCrate

Bibliothek · Teilabdeckung

4.957.664 npm · Downloads der Expo-Kamera für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-camera)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `CameraView, useCameraPermissions` | Camera::open, Oberflächenschlüssel |
| `onBarcodeScanned, takePictureAsync` | Camera::scan und media::camera |

## Funktion portieren

Verschieben Sie die Kameraroute in eine separate Szene mit Auflösung, Inline-Vorschau, Attach/Detach-Status und Scan-Abonnement. Separate Fotos, Aufnahme und Verarbeitung von Frames als eigenständige Funktionen.

### Kamera, Auflösung und eingebautes Fenster

Weisen Sie einer Instanz der Oberfläche eine permanente ID zu, verarbeiten Sie die Auflösung getrennt vom Vorhandensein der Kamera und schließen Sie die Ressource, wenn Sie sie verlassen.

**Исходная интеграция**

```tsx
import { CameraView, useCameraPermissions } from "expo-camera";
import { Button } from "react-native";

export function Scanner({ scan }: { scan: (data: string) => void }) {
  const [permission, ask] = useCameraPermissions();
  if (!permission?.granted) return <Button title="Enable camera" onPress={ask} />;
  return <CameraView facing="back" barcodeScannerSettings={{ barcodeTypes: ["qr"] }}
    onBarcodeScanned={event => scan(event.data)} />;
}
```

**API FFCrate для переноса**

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

Öffnen Sie die Kamera, verlassen Sie die Szene und stellen Sie sicher, dass die Ressource kostenlos ist.

### Barcodes, Foto und Verarbeitung

Wählen Sie für den Scanner das unterstützte BarcodeFormat aus. Foto und Scan geben verschiedene Nutzlasten zurück, Sie können sie mit Aktions-IDs verdünnen.

**Änderungen überprüfen**

Erkennen Sie einen QR und bestätigen Sie, dass der Reshot die Aktion nicht zweimal auslöst.

## Ergebnis prüfen

Verweigern Sie die Berechtigung, erstellen Sie das Fenster neu, drehen Sie das Gerät und überprüfen Sie jeden erforderlichen Barcode.

## Was FFCrate unterstützt

Die Wahl der Aufnahmemodi und der Kamera hängt vom Betriebssystem, der Geräteversion und der verfügbaren Schnittstelle ab.

[FFCrate-Dokumentation](/de/api/#ffcrate-media) · [Primärquelle](https://docs.expo.dev/versions/latest/sdk/camera/)
