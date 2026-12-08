# TanStack Virtual → FFCrate

Library · Partial coverage

7,226 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/TanStack/virtual)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `useVirtualizer, estimateSize, measureElement` | VirtualRows, line size and viewport |
| `scrollToIndex, getItemKey, scrollOffset` | FlashList, key and offset |

## Port the feature

Move stable string keys, overscan and anchor position. Use VirtualRows for the same height, start with FlashList for simple listings.

### Virtual window and measurement

Save the overscan and size estimation where they affect UX. For variable height, confirm the measurements after changing the window size.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**Check your changes**

Compare the quick scroll list of variable heights.

[Example reference](/components/virtual-rows/)

### Anchor and software scrolling

Link the index to the current sample. When inserted on the top, restore the position on the ID and relative bias.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Check your changes**

Filter half of the list, go back to the previous record.

[Example reference](/components/flash-list/)

## Verify the result

Insert the lines above the visible area and measure the scroll jump. Repeat with several row heights.

## What FFCrate supports

If the original virtualizer measures arbitrary elements, transfer the rules of measurement and offset separately.

[FFCrate documentation](/libraries/layout/) · [Primary source](https://tanstack.com/virtual/latest)
