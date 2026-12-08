# Column

纵向排列子节点，统一设置间距。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/column/) · [内建实例](/playground/embed/components/column/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Project" />
            <Text text="Printing site"/>
        </View>
    }
}
```

## 示例

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn column(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column align={Align::Center} gap={8.0}>
            <Text bold={true} text="Project Atlas"/>
            <Text text="Design review"/>
            <Text color_role={ColorRole::Positive} text="Report is ready"/>
        </Column>
    }
}
```

## 方法

- `gap`(`f32`)——逻辑像素中的女儿节点之间的距离.
- `align`(`Align`)——女儿节点的横向对齐.
- `flex`(`f32`)——一个节点在母流中接收的自由空间的份额.

### 垂直流

将签名、输入和提示字段集成到一个区块`gap`设置邻居之间的间隔，而`padding`留下整个列的边缘。

### 空间分配

给列中可滚动的区域设置 `flex(1.0)`，让它占满顶部和底部之间的剩余空间。在列布局中，`Align` 控制水平对齐。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.column)
