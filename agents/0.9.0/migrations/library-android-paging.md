# AndroidX Paging → FFCrate

Library · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `PagingSource, Flow<PagingData>, LoadState` | request key, pending and result |
| `LazyPagingItems, itemKey, placeholders` | VirtualRows, record key, skeleton |

## Port the feature

Separate the PagingSource key and RemoteMediator from the list. Post page status, errors and stable IDs to the scene, show downloaded FlashList strings.

### Page Key and LoadState

Save remoteKey, page size, and separate refresh/append errors. Deduplication of overlapping pages by entry ID.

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

Add a duplicate page and repeat after-error.

### Lazy items and anchor

Separately model the placeholder and the registered records. Save the anchor by ID when prepend changes indexes.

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

Test prepend over scrolling when loading slowly.

[Example reference](/components/virtual-rows/)

## Verify the result

Replay refresh after reconnect, prepend from the previous key, and repeat after failed append.

## What FFCrate supports

Virtualization is there. Paging orchestration, inter-question cancellation, and local database writing remain applied.

[FFCrate documentation](/libraries/layout/) · [Primary source](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)
