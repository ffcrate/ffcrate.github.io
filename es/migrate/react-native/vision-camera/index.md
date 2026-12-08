# VisionCamera → FFCrate

Biblioteca · Cobertura parcial

9,676 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/margelo/react-native-vision-camera)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Camera, useCameraDevice, useCameraPermission` | `Camera, Facing, Request/Reply` |
| `CodeScanner, FrameProcessor, isActive` | Camera::Scan o adaptador de marco nativo |

## Porta la función

Compare la cámara, la superficie incorporada, la resolución y el formato de exploración. Comience con la cámara, luego tome los marcos y transmita los datos de análisis en el camino nativo apropiado.

### Vista previa, cara y permisos

Estabilizar la tecla de cámara y abrirla sólo después de una resolución positiva. Cerrarla cuando salga de la página.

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

Revoque el permiso, cambie la cámara y repita la entrada.

### Procesadores de escáner y marco

Traducir los escaneos a formatos soportados. Aplicar un contrato nativo independiente con un presupuesto de marco a sus propios procesadores de marco.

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

**Verifica los cambios**

Compruebe una etiqueta borrosa y correcta y sin eventos después de cerrar.

## Comprueba el resultado

Compruebe el cambio de orientación, la negativa de permiso, códigos de barras soportados, la liberación de la cámara y el desplazamiento simultáneo.

## Qué admite FFCrate

El conjunto de codecs, formatos de código de barras y ajustes de dispositivo dependen del host. Los plugins de Procesador de marco de VisionCamera y complementos de ML se transfieren por separado.

[Documentación de FFCrate](/es/api/#ffcrate-media) · [Fuente primaria](https://visioncamera.margelo.com/docs)
