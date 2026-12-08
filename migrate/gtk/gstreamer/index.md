# GStreamer → FFCrate

Library · Needs an adapter

3,381 GitHub · GStreamer mirror stars at 2026-12-04. [Source of indicator](https://github.com/GStreamer/gstreamer)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `uridecodebin, appsink, video sink` | ffcrate-video for playback or GStreamer port |
| `GstBus, EOS, pipeline state` | Action, result, close and host event |

## Port the feature

Highlight the requirements for source, decoding, transformation and flow processing. Use ffcrate-video to play, and leave complex pipelines in the host service.

### Pipeline, sinks and embedded video

For normal playback, specify Source and ID. Leave your pipelines with frame processing in a specialized native adapter.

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

Compare file opening and decoder error.

### Bus, EOS and cleanup

Translate the loading/play/error states and the termination signal. Process the message using the ID of a resource that is still active.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Check your changes**

Close the video before EOS processing and open another.

## Verify the result

Check for position change, source errors, resource release, and network recovery.

## What FFCrate supports

FFCrate provides the surface and operations of the player. Connect the user decoders through a separate adapter.

[FFCrate documentation](/api/#ffcrate-video) · [Primary source](https://gstreamer.freedesktop.org/documentation/)
