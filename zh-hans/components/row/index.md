# Row

并排放置子节点，并设置行内的纵向对齐。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/row/) · [内建实例](/playground/embed/components/row/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, caption: &str) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text="Parts"/>
            <Spacer class="flex-1" />
            <Text text={caption}/>
        </Row>
    }
}
```

## 示例

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn row(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={12.0}>
            <Text bold={true} text="Project Atlas"/>
            <Spacer flex={1.0}/>
            <Text color_role={ColorRole::Positive} text="in work"/>
        </Row>
    }
}
```

## 方法

- `align`(`Align`)——一行内的垂直对齐.
- `gap`(`f32`)——相邻元素间的间距.
- `child / children`(`Node / collection Node`)——元素的顺序对应添加的顺序.

### 水平流

将标志、名称和按钮放在一边，使用`Align::Center`以便不同高度的元素具有相同的垂直中间。

### 适应宽度

请输入签名`flex(1.0).wrap(true)` ,如果它需要占据行剩余的，并移动。 使用 Grid 用于几个行，共通列。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.row)
