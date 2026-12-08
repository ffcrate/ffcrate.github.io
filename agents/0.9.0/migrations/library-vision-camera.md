# VisionCamera → FFCrate

Library · Partial coverage

9,676 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/margelo/react-native-vision-camera)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Camera, useCameraDevice, useCameraPermission` | `Camera, Facing, Request/Reply` |
| `CodeScanner, FrameProcessor, isActive` | Camera::Scan or Native Frame Adapter |

## Port the feature

Compare the camera, the built-in surface, the resolution and the scan format. Start with the Camera, then take the frames and transmit the analysis data in the appropriate native path.

### Preview, facing and permissions

Stabilize the camera key and open it only after positive resolution. Close it when you leave the page.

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

Revoke permission, change camera, and repeat entry.

### Scanner and Frame Processors

Translate the scans to supported formats. Apply a separate native contract with a frame budget to your own frame processors.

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

**Check your changes**

Check for a blurred and correct label and no events after closing.

## Verify the result

Check the change of orientation, refusal of permission, supported barcodes, camera release and simultaneous scrolling.

## What FFCrate supports

The set of codecs, barcode formats and device settings depend on the host. VisionCamera Frame Processor plugins and ML add-ons are transferred separately.

[FFCrate documentation](/api/#ffcrate-media) · [Primary source](https://visioncamera.margelo.com/docs)
