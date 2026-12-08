# TanStack Table → FFCrate

Library · Partial coverage

28,706 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/TanStack/table)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `useReactTable, columnDefs, getCoreRowModel` | ffcrate-table, diagram and filter state |
| `getRowId, rowSelection, pagination` | write key, line projection and VirtualRows |

## Port the feature

Remove column definitions, row ID, filters, sorting, and pagination from the headless row model. Submit typed lines to the ffcrate-table and make the state filter part of the route/model.

### Columns, row model and filters

Both schemas expose an Order column and a Title column, use the order ID as the row key and derive display cells before drawing.

**Исходная интеграция**

```tsx
const table = useReactTable({
  data: orders,
  columns: [{ accessorKey: "id", header: "Order" }, { accessorKey: "title", header: "Title" }],
  getRowId: order => String(order.id),
  getCoreRowModel: getCoreRowModel(),
});
```

**API FFCrate для переноса**

`order_columns.rs`

```rust
const COLUMNS: [&str; 2] = ["Order", "Title"];

fn order_cells(id: u64, title: &str) -> (u64, [String; 2]) {
    (id, [id.to_string(), title.to_owned()])
}
```

**Check your changes**

Give two orders the same title. Confirm that their row keys remain distinct.

### Controlled state, selection and virtualization

Determine whether the server or UI sorts and filters. Store the choice by key, not the index of the current page.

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

Change the page and go back to the selected entry.

[Example reference](/components/virtual-rows/)

## Verify the result

Check the sorting after the filter, page change, computable columns, and the focus of the edited string.

## What FFCrate supports

The ffcrate-table has filters and columns. Line trees, grouping and column pinning depend on the implementation of the screen.

[FFCrate documentation](/libraries/table/) · [Primary source](https://tanstack.com/table/latest)
