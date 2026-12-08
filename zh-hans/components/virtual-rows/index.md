# VirtualRows

用自定义行视图渲染定高列表的可见范围。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/virtual-rows/) · [内建实例](/playground/embed/components/virtual-rows/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, rows: Vec<Node>) -> Node {
    let key = cx.action("rows");
    view! { <VirtualRows key={key} row_height={42.0} overscan={4}>{rows}</VirtualRows> }
}
```

## 示例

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

## 方法

- `row_height`(`f32`)——沿滚动轴的固定字符串大小.
- `overscan`(`usize`)——可见区域前后的列预备.
- `children`(`Iterable<Node>`)——每行标注.

### 自己的内容线

通过`children`的小卡、单元或按钮传输，请按`row_height`以最高内容为准，以便邻近的行保持相同的步骤。

### 虚拟化界限

场景将传递所有行的树木. 分解和分解为可见的行和库存进行。 互动节点的钥匙从记录 ID 提取。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.virtual_rows)
