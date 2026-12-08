# FlashList → FFCrate (英语).

图书馆 · 可移动

7,260 GitHub 恒星,位于2026-12-04. [指标来源](https://github.com/Shopify/flash-list) 星等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `FlashList, renderItem, keyExtractor` | FlashList:: 新建和数据密钥 |
| `getItemType, estimated sizes, maintainVisibleContentPosition` | VirtualRow, 测量和恢复锚 |

## 移植步骤

移动项目ID、字符串类型和估计大小。从 FlashList 开始,如果需要可变高度,请检查VirtualRows,并按住编辑模型到字符串键。

### 数据、密钥和行类型

保存ID和您对行的测量方式, 将视觉状态记录在记录中。 将不同类型项目设置为单独的函数 。

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**检查修改**

通过混合录音滚动,然后重新安排内容.

[示例参考](/zh-hans/components/flash-list/)

### 列表高度和锁定

如果高度不同,请比较测量的版本。在顶部插入会使用可见记录的密钥进行处理并抵消。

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

在当前记录上方插入该记录,在前后比较滚动.

[示例参考](/zh-hans/components/virtual-rows/)

## 验证结果

测量快速翻转后的长列表和填充率,从顶部插入/删除行时保留位置。

## FFCrate 支持的功能

FlashList React 元素的槽和处理算法是不可携带的.

[FFCrate 文档](/zh-hans/components/flash-list/) · [主要来源](https://shopify.github.io/flash-list/)
