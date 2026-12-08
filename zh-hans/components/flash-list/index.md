# FlashList

用带键的 FlashItem 值渲染长列表的可见部分。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/flash-list/) · [内建实例](/playground/embed/components/flash-list/)

## JSX

```rust
use ffcrate::{FlashItem, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, records: Vec<FlashItem>) -> Node {
    let key = cx.action("lines");
    view! { <FlashList key={key} height={210.0} row_height={38.0} items={records}/> }
}
```

## 示例

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

## 方法

- `items`(`Iterable<FlashItem>`)——记录按显示顺序排列.
- `row_height / overscan`(`f32 / usize`)——等列高度和备用线数.
- `action`(`u64`)——按下条目的按键动作.

### 数据而不是树线

每个记录都必须输送`FlashItem`与固定 ID、名称和第二行。 可通过`numbered`创建编号来源来测试性能。

### 活动与生产力

雷德勒将可见的窗口和几个备份行分解。 按下时，请阅读`Action::item`以确定分类或过滤后记录。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.flash_list)
