# AndroidX Media3 → FFCrate

Library · Partial coverage

3,104 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/androidx/media)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `ExoPlayer, PlayerView, MediaItem` | `ffcrate-video, inline Player, Source` |
| `MediaSessionService, TrackSelection, PiP` | MediaMetadata, subtitle_language and PiP |

## Port the feature

Dilute Player, ExoPlayer datasource, and MediaSession. Move the surface, play state, and external ffcrate-video commands, and leave the Media3 host for DRM and special sources.

### ExoPlayer and Surface

One instance of Player is chained to one surface by key. Dilute playWhenReady, network readiness and error.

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

First play, then close and repeat the opening.

### MediaSession, Subtitles and PiP

Check the availability of the host's system session. Move caching and track selection separately if the script uses them.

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

Check the lock screen, track change and return from the PiP.

## Verify the result

Check BT/lock-screen commands, change track, position and playback when closing the window.

## What FFCrate supports

FFCrate uses a host system player. Media3 datasource/DRM/offline pipeline needs to be integrated separately.

[FFCrate documentation](/api/#ffcrate-video) · [Primary source](https://developer.android.com/media/media3)
