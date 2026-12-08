# TanStack Virtual → FFCrate (韩语).

· 部分报道

7,226 GitHub星等为2026-12-04. [指标来源](https://github.com/TanStack/virtual) ⁇ .

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `useVirtualizer, estimateSize, measureElement` | 虚拟窗口、行大小和视图端口 |
| `scrollToIndex, getItemKey, scrollOffset` | 闪存、 密钥和冲销 |

## 移植步骤

移动稳定的字符串键、 超扫描和锁定位置。 在同一高度使用 VirtualRows , 以 FlashList 开头, 简单列出 。

### 虚拟窗口和计量

保存影响 UX 的超扫描和大小估计。 对于可变高度, 在改变窗口大小后确认测量值 。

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

比较可变高度的快速滚动列表.

[示例参考](/zh-hans/components/virtual-rows/)

### 锁定和软件滚动

将索引链接到当前样本。插入顶部时,恢复ID上的位置和相对偏差。

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**检查修改**

过滤列表的一半, 回溯上一个记录.

[示例参考](/zh-hans/components/flash-list/)

## 验证结果

插入可见区域上方的行并测量滚动跳动。用多个行高重复。

## FFCrate 支持的功能

如果原虚拟化者测量任意元素,则转移测量规则,并分别抵消.

[FFCrate 文档](/zh-hans/libraries/layout/) · [主要来源](https://tanstack.com/virtual/latest)
