# Камера Expo FFCrate

Библиотека · Частичное покрытие

4 957 664 загрузок npm · expo-camera за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-camera)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `CameraView, useCameraPermissions` | Camera::open, ключ поверхности |
| `onBarcodeScanned, takePictureAsync` | Camera::scan и media::camera |

## Как перенести

Перенесите route камеры в отдельную сцену с разрешением, inline preview, состоянием attach/detach и подпиской на scan. Разделите фото, запись и обработку кадров как самостоятельные возможности.

### Камера, разрешение и встроенное окно

Одному экземпляру поверхности назначьте постоянный ID. Обрабатывайте разрешение отдельно от наличия камеры и закрывайте ресурс при уходе.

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

**Что проверить**

Откройте камеру, покиньте сцену и проверьте, что ресурс свободен.

### Штрихкоды, фото и обработка

Для сканера выберите поддерживаемые BarcodeFormat. Фото и скан возвращают разные payload, развести их можно ID действия.

**Что проверить**

Распознайте один QR и подтвердите, что повторный кадр не запускает действие дважды.

## Проверка результата

Откажите в разрешении, пересоздайте окно, поверните устройство и проверьте каждый требуемый штрихкод.

## Что поддерживается в FFCrate

Выбор режимов записи и камера зависят от ОС, версии устройства и доступного интерфейса.

[Документация FFCrate](/ru/api/#ffcrate-media) · [Первоисточник](https://docs.expo.dev/versions/latest/sdk/camera/)
