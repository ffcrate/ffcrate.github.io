# FlashList

Render the visible portion of a long list from keyed FlashItem values.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/flash-list/) · [Built-in example](/playground/embed/components/flash-list/)

## JSX

```rust
use ffcrate::{FlashItem, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, records: Vec<FlashItem>) -> Node {
    let key = cx.action("lines");
    view! { <FlashList key={key} height={210.0} row_height={38.0} items={records}/> }
}
```

## Example

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

## Methods

- `items` (`Iterable<FlashItem>`) — Records in order of display.
- `row_height / overscan` (`f32 / usize`) — Equal row height and number of spare lines.
- `action` (`u64`) — ItemPress action for pressed entry.

### Data instead of tree

Transmit each record `FlashItem` with a permanent ID, name and second line. For the performance test you can create a numerated source through `numbered`.

### Activities and Productivity

Renderer dissolves the visible window and several back lines. When you click, read `Action::item`, to determine the record after sorting or filtering.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.flash_list)
