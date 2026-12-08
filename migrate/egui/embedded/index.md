# Embedded Slint / embedded-graphics → FFCrate

APIs and Standards · Need to add

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `no_std, Display, Platform` | External Canvas Host and Input Protocol |
| `DrawTarget, dirty region` | Canvas, Limitation of Composition Area |

## Port the feature

Select display, RAM, input and frame rate. Leave the Rust directory without std where it supports it, define your own Canvas and frame pipeline, then move one small screen.

### Input, display and memory

Lock the ABI display, input types, and memory budget. Select one screen before the entire application migrates.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Check your changes**

Measure memory and latency input on a particular device.

### Pixel output and partial updates

Match coordinates, sizes, and update areas. If you don't have a backend, save the card output for the adapter.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Check your changes**

Check the corners of the screen and work with a minimal buffer.

## Verify the result

Collect a target board, measure RAM/flash, touch latency and re-drawing without hardware acceleration.

## What FFCrate supports

There is no ready-made BSP, HAL for boards, scheduler and display drivers in FFCrate.

[FFCrate documentation](/libraries/core/) · [Primary source](https://docs.slint.dev/latest/docs/slint/guide/platforms/embedded/)
