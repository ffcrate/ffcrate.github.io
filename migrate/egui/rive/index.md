# Rive → FFCrate

Library · Need to be added

1,275 stars GitHub · Rive native runtime at 2026-12-04. [Source of indicator](https://github.com/rive-app/rive-runtime)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Rive artboard, triggers, inputs` | Enum status, Motion, Teams |
| `.riv assets, mesh, runtime` | Vector Poses or Fallback Video |

## Port the feature

Remove the list of artboards, state machines, and inputs. For simple scenes, move contours, Motion, and a typed transition graph. For complex ones, keep exporting to a verifiable format along with a state contract.

### State machine parameters

Highlight transition inputs and waiting rules. For an interactive asset, confirm the backend or transfer simple states to Scene.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Check your changes**

Give the trigger during active animation and compare the transition.

### Exports and reserve resource

The basic visual scenario express Motion. Interactivity of the complex composition save the adapter, static or video fallback agree separately.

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

Check the visual frame and acceptable behavior offline.

## Verify the result

Check the switching of multiple inputs, the previous frame at cancellation and the stability of the size of the pattern.

## What FFCrate supports

Imports .riv and Rive editor/runtime integration are not available.

[FFCrate documentation](/libraries/animation/) · [Primary source](https://github.com/rive-app/rive-runtime)
