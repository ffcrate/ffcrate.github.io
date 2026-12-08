# FlashList → FFCrate

Library · Can be moved

7,260 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/Shopify/flash-list)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `FlashList, renderItem, keyExtractor` | FlashList:::new and keys to data |
| `getItemType, estimated sizes, maintainVisibleContentPosition` | VirtualRows, measuring and restoring anchor |

## Port the feature

Move item IDs, string types, and estimated size. Start with FlashList, check VirtualRows if you need a variable height, and hold the editing model to the string key.

### Data, key and line type

Save the ID and the way you measure the rows, keep the visual states on record. Set the different types of Items as a separate function.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Check your changes**

Scroll through the mixed recordings, then rearrange the contents.

[Example reference](/components/flash-list/)

### List height and anchor

If the heights are different, compare the measured version. Inserts on the top are processed using the key of the visible record and offset.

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

Insert the record above the current one, compare the scrolling before and after.

[Example reference](/components/virtual-rows/)

## Verify the result

Measure the long list and fill rate after quick fling, save the position when inserting/deleting the line from the top.

## What FFCrate supports

Slots and processing algorithm of FlashList React elements are not portable.

[FFCrate documentation](/components/flash-list/) · [Primary source](https://shopify.github.io/flash-list/)
