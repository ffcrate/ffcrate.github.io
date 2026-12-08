# Cámara Expo → FFCrate

Biblioteca · Cobertura parcial

4,957,664 npm · descargas expo-camera para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-camera)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `CameraView, useCameraPermissions` | Camera::open , llave de superficie |
| `onBarcodeScanned, takePictureAsync` | Camera::scan y media::camera |

## Porta la función

Mueva la ruta de la cámara a una escena separada con resolución, vista previa en línea, adjuntar / desprender el estado y la suscripción a la exploración. fotos separadas, marcos de grabación y procesamiento como características independientes.

### Cámara, resolución y ventana incorporada

Asignar un ID permanente a una instancia de la superficie. Procesar la resolución por separado de la presencia de la cámara y cerrar el recurso al salir.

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

**Verifica los cambios**

Abre la cámara, deja la escena y asegúrate de que el recurso sea gratuito.

### Códigos de barras, foto y procesamiento

Para el escáner, seleccione el BarcodeFormat compatible. Foto y escáner devuelve diferentes cargas de pago, puede diluirlas con ID de acción.

**Verifica los cambios**

Reconozca un QR y confirme que el reshot no activa la acción dos veces.

## Comprueba el resultado

Rechazar permiso, recrear la ventana, girar el dispositivo y comprobar cada código de barras requerido.

## Qué admite FFCrate

La elección de modos de grabación y la cámara depende del sistema operativo, la versión del dispositivo y la interfaz disponible.

[Documentación de FFCrate](/es/api/#ffcrate-media) · [Fuente primaria](https://docs.expo.dev/versions/latest/sdk/camera/)
