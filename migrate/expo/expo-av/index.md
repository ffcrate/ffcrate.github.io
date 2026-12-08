# Expo Audio / Expo Video → FFCrate

Library · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `useVideoPlayer, VideoView, replace` | `ffcrate-video, Player::open_inline, close` |
| `useAudioPlayer, media controls, subtitles` | `ffcrate-audio, ffcrate-video, MediaMetadata` |

## Port the feature

Dilute audio, video and media session politics. Use ffcrate-audio for sound and ffcrate-video for surface, position, subtitles and commands. Separately test background modes.

### Built-in player and closure

The player needs a permanent ID and the correct surface owner, so keep your position for fullscreen and back transitions.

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

Start playing, go to fullscreen and go back to the card.

### Sound, media session and subtitles

Spread audio and video into packages, add only the desired features. Media session and PiP connect after checking the host API.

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

Check the lock screen pause and no function on the unsupported OS.

## Verify the result

Restart the screen with active audio, check media keys, PiP, subtitles, call interruption, and unsupported responses.

## What FFCrate supports

Support for PiP, DRM, buffering, and formats depends on the host and source.

[FFCrate documentation](/api/#ffcrate-video) · [Primary source](https://docs.expo.dev/versions/latest/sdk/video/)
