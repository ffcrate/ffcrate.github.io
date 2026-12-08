# AVFoundation → FFCrate

SDK · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `AVPlayer, AVPlayerLayer, AVPlayerItem` | `ffcrate-video, inline Player, Source` |
| `AVCaptureSession, AVCaptureDeviceInput` | Camera, Facing and Adapter for Special Formats |

## Port the feature

Separate AVCaptureSession, AVPlayer and media editing. For camera and playback, use ffcrate-media/video/audio. For complex filters and export, leave the AVFoundation bridge.

### AVPlayer and layer

Move the control of the source and state of the player, select the subtitle/media session according to the capabilities of the host.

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

Go to fullscreen and back to inline, check the position.

### Camera, capture session and formats

Make start/stop part of the visible screen. Separately check the frame format and access to capture output.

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

Close the screen before the camera event and confirm the session release.

## Verify the result

Check the video/audio session, camera closure, interruption and availability of required tracks and codecs.

## What FFCrate supports

The timeline editor, long exports and full access to staff depend on the adapter.

[FFCrate documentation](/api/#ffcrate-media) · [Primary source](https://developer.apple.com/av-foundation/)
