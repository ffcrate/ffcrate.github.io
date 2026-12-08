# video_player → FFCrate

Library · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `VideoPlayerController, VideoPlayer` | Player::open_inline and Source |
| `seekTo, setLooping, dispose` | `Control, PlaybackOptions, fullscreen, close` |

## Port the feature

Move the controller initialization and source state, progress and error. Select the built-in ffcrate-video surface and explicitly pause it when you close the screen.

### Controller and surface

Give one controller an ID, give the same surface, respond to the status before the play button appears.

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

Check the missing source, preparation and pause in the card.

### Seek, loop, dispose and fullscreen

Independently set the position and cycle. Close the resource when you delete the owner, check the PiP only on the right host.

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

Turn the screen during playback and compare the position.

## Verify the result

Check seek at buffering, renewal, PiP, and source change at active playback.

## What FFCrate supports

System decoders, HLS, and format support depend on the host.

[FFCrate documentation](/api/#ffcrate-video) · [Primary source](https://pub.dev/packages/video_player)
