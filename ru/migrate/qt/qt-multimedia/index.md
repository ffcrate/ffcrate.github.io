# Мультимедиа Qt - FFCrate

SDK · Частичное покрытие

123 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/qt/qtmultimedia)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `QMediaPlayer, QVideoSink, QMediaFormat` | ffcrate-video и Player |
| `QCamera, QMediaCaptureSession` | `Camera::open/close, media capture` |

## Как перенести

Выделите MediaPlayer, CaptureSession и аудиовходы, разнесите в ffcrate-video, ffcrate-media и ffcrate-audio. Пользовательские кодеки и D-Bus интеграцию оставьте хосту.

### Видео и состояние транспорта

Проверьте поддерживаемые кодеки до переключения. Привяжите состояние плеера и поверхность по ID.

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

Проверьте обработку неподдерживаемого формата и seek.

### Камера, захват и устройства

Срок жизни capture session свяжите с экраном. Необходимые форматы и разрешения зафиксируйте для каждого хоста.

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

Отзовите разрешение, повторите открытие и остановите сессию.

## Проверка результата

Проверьте permission, capabilities кодеков, громкость и восстановление поверхности.

## Что поддерживается в FFCrate

Доступ на Linux и кодеки стороннего backend не поддерживаются в общем рантайме FFCrate.

[Документация FFCrate](/ru/api/#ffcrate-video) · [Первоисточник](https://doc.qt.io/qt-6/qtmultimedia-index.html)
