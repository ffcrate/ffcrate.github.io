# TanStack 表 ^ FFCrate (韩语).

· 部分报道

28,706 GitHub星等为2026-12-04. [指标来源](https://github.com/TanStack/table).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `useReactTable, columnDefs, getCoreRowModel` | ffcrate-table、图表和过滤状态 |
| `getRowId, rowSelection, pagination` | 写入密钥、 行投影和 VirtualRow |

## 移植步骤

从无头行模式中删除列定义、行ID、过滤器、排序和页码。向 ffcrate-table 提交打字线,使状态过滤器成为路线/模式的一部分。

### 列、行模型和过滤器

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

**检查修改**

Give two orders the same title. Confirm that their row keys remain distinct.

### 控制状态、选择和虚拟化

确定服务器或UI排序和过滤器。按键存储选择,而不是当前页面的索引。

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

**检查修改**

更改页面并返回所选条目.

[示例参考](/zh-hans/components/virtual-rows/)

## 验证结果

检查过滤器后的排序、页面更改、可计算列以及编辑字符串的焦点。

## FFCrate 支持的功能

ffcrate-table有过滤器和列,线树,编组和列披针取决于屏幕的执行.

[FFCrate 文档](/zh-hans/libraries/table/) · [主要来源](https://tanstack.com/table/latest)
