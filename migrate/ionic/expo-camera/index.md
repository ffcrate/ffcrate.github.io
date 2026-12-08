# Expo Camera → FFCrate

Library · Partial coverage

4,957,664 npm · expo-camera downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-camera)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `CameraView, useCameraPermissions` | Camera::open, surface key |
| `onBarcodeScanned, takePictureAsync` | Camera::scan and media::camera |

## Port the feature

Move the camera route to a separate scene with resolution, inline preview, attach/detach status and scan subscription. Separate photos, recording and processing frames as stand-alone features.

### Camera, resolution and built-in window

Assign a permanent ID to one instance of the surface. Process the resolution separately from the presence of the camera and close the resource when leaving.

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

**Check your changes**

Open the camera, leave the scene and make sure the resource is free.

### Barcodes, photo and processing

For the scanner, select the supported BarcodeFormat. Photo and scan return different payloads, you can dilute them with action IDs.

**Check your changes**

Recognise one QR and confirm that the reshot does not trigger the action twice.

## Verify the result

Refuse permission, recreate the window, turn the device and check each required barcode.

## What FFCrate supports

The choice of recording modes and the camera depends on the OS, the device version and the available interface.

[FFCrate documentation](/api/#ffcrate-media) · [Primary source](https://docs.expo.dev/versions/latest/sdk/camera/)
