# UIKit → FFCrate

SDK · Needs an adapter

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `UIViewController, UITableView, UIStackView` | `Scene, View, FlashList` |
| `addChild, delegate, safeAreaInsets` | Embedded, viewport, messages |

## Port the feature

Select a screen under one UIViewController. Save parent navigation, keyboard manager and rights. FFCrate surface connect via Embedded and Canvas implementation, delegates assign events.

### UIViewController and List

Remove the controller's responsibility for data and input. Move the table by stable segments and row height.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Check your changes**

Open the list with mixed heights, change the Dynamic Type.

[Example reference](/components/flash-list/)

### Delegate, Delegate and Safe Area

Save UIKit as the parent of the scene. Pass the safe area and the dimensions once, and the back-ups through a known protocol.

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

Check the turn, keyboard and closing of the container.

## Verify the result

Compare lifecycle with dismiss, sheet, rotation and task switch, VoiceOver and native gestures.

## What FFCrate supports

There is no ready-made automatic UIViewController wrapper for any project. UIKit API integration is saved by the application adapter.

[FFCrate documentation](/api/#ffcrate-brownfield) · [Primary source](https://developer.apple.com/documentation/uikit)
