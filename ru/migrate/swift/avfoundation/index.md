# AVFoundation → FFCrate

SDK · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `AVPlayer, AVPlayerLayer, AVPlayerItem` | `ffcrate-video, inline Player, Source` |
| `AVCaptureSession, AVCaptureDeviceInput` | Camera, Facing и адаптер для специальных форматов |

## Как перенести

Разделите AVCaptureSession, AVPlayer и редактирование медиа. Для камеры и воспроизведения используйте ffcrate-media/video/audio. Сложные фильтры и экспорт оставьте AVFoundation-мосту.

### AVPlayer и слой

Перенесите управление источником и состоянием плеера, выделите subtitle/media session по возможностям хоста.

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

**Что проверить**

Перейдите в fullscreen и снова в inline, проверьте позицию.

### Камера, capture session и форматы

Сделайте start/stop частью видимого экрана. Отдельно проверьте формат кадра и доступ к capture output.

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

Закройте экран до события камеры и подтвердите освобождение сессии.

## Проверка результата

Проверьте видео/audio session, закрытие камеры, прерывание и наличие требуемых tracks и codecs.

## Что поддерживается в FFCrate

Редактор таймлайна, долгий экспорт и полный доступ к кадрам зависят от адаптера.

[Документация FFCrate](/ru/api/#ffcrate-media) · [Первоисточник](https://developer.apple.com/av-foundation/)
