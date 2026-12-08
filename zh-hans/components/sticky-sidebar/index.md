# StickySidebar

周围内容滚动时，让侧栏贴住视口边缘。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/sticky-sidebar/) · [内建实例](/playground/embed/components/sticky-sidebar/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, filters: Node, results: Node) -> Node {
    view! {
        <Row class="gap-4">
            <StickySidebar key={cx.action("filters")} width={180.0} spacing={(12.0, 12.0)}>
                {filters}
            </StickySidebar>
            <View class="flex-1">{results}</View>
        </Row>
    }
}
```

## 示例

```rust
use ffcrate::{Node, hooks::Scope, view};

fn sticky_sidebar(cx: &mut Scope<'_>) -> Node {
    let count = knob(cx, "sticky-sidebar", "rows")
        .parse::<u16>()
        .unwrap_or(18);
    let height = knob(cx, "sticky-sidebar", "height")
        .parse::<f32>()
        .unwrap_or(210.0);
    let filters: Vec<_> = (1..=9)
        .map(|i| view! { <Text text={format!("Filter {i}")} height={20.0}/> })
        .collect();
    let results: Vec<_> = (1..=count)
        .map(|i| view! { <Text text={format!("Entry {i}")} height={28.0}/> })
        .collect();
    view! {
        <ScrollView key={11} height={height}>
            <Row gap={10.0}>
                <StickySidebar key={12} spacing={(6.0, 6.0)} width={103.0}>
                    <View class="p-2 bg-control" gap={6.0}>{filters}</View>
                </StickySidebar>
                <View class="flex-1 gap-2">{results}</View>
            </Row>
        </ScrollView>
    }
}
```

## 方法

- `new`(`(u64, impl Into<Node>)`)——稳定非零键和任意面板内容.
- `spacing`(`(f32, f32)`)——脱离可见卷轴区域的上下边缘.
- `Node::width`(`f32`)——转换为节点后的面板宽度.

### 总体扫描结果

将日志向下转到底部过滤器，在打开时，面板会立即与日志一起移动，直到它的顶部固定。

### 短、长板

将小型过滤器插入，以比较行为。 将侧面板放入一个扩展的细胞 Row 或 Grid 与结果。 细胞高度设置移动限制。

[Rust API](/api/rust/ffcrate/struct.StickySidebar.html)
