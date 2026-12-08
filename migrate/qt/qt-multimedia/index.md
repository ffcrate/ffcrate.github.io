# Qt Multimedia → FFCrate

SDK · Partial coverage

123 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/qt/qtmultimedia)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `QMediaPlayer, QVideoSink, QMediaFormat` | ffcrate-video and Player |
| `QCamera, QMediaCaptureSession` | `Camera::open/close, media capture` |

## Port the feature

Select MediaPlayer, CaptureSession and audio inputs, spread to ffcrate-video, ffcrate-media and ffcrate-audio. Custom codecs and D-Bus integration leave the host.

### Video and state of transport

Check supported codecs before switching. Link player status and surface by ID.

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

**Check your changes**

Check the unsupported format processing and seek.

### Camera, capture and devices

Link the lifespan of the capture session to the screen. Set the required formats and permissions for each host.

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

Revoke permission, reopen and stop the session.

## Verify the result

Check the permissions, capabilities of codecs, volume and surface recovery.

## What FFCrate supports

Access to Linux and third-party backend codecs are not supported in FFCrate's shared runtime.

[FFCrate documentation](/api/#ffcrate-video) · [Primary source](https://doc.qt.io/qt-6/qtmultimedia-index.html)
