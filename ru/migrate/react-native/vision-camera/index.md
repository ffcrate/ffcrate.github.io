# VisionCamera — FFCrate

Библиотека · Частичное покрытие

9 676 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/margelo/react-native-vision-camera)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Camera, useCameraDevice, useCameraPermission` | `Camera, Facing, Request/Reply` |
| `CodeScanner, FrameProcessor, isActive` | Camera::scan или нативный адаптер кадров |

## Как перенести

Сопоставьте характеристики камеры, встроенную поверхность, разрешение и формат сканирования. Начните с Camera, дальше берите кадры и передавайте данные анализа по подходящему нативному пути.

### Превью, facing и разрешения

Стабилизируйте ключ камеры и открывайте её только после положительного разрешения. Закрывайте при уходе со страницы.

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

Отзовите разрешение, смените камеру и повторите вход.

### Сканер и frame processors

Сканирование переведите по поддерживаемым форматам. К собственным frame processors примените отдельный нативный контракт с бюджетом кадра.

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

**Что проверить**

Проверьте размытую и корректную метку и отсутствие событий после закрытия.

## Проверка результата

Проверьте смену ориентации, отказ от разрешения, поддерживаемые штрихкоды, освобождение камеры и одновременную работу со скроллом.

## Что поддерживается в FFCrate

Набор кодеков, barcode-форматов и настройки устройства зависят от хоста. VisionCamera Frame Processor plugins и ML-надстройки переносите отдельно.

[Документация FFCrate](/ru/api/#ffcrate-media) · [Первоисточник](https://visioncamera.margelo.com/docs)
