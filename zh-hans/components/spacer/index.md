# Spacer

留出固定空隙，或用空白填满剩余空间。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/spacer/) · [内建实例](/playground/embed/components/spacer/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row>
            <Text text="Project ID"/>
            <Spacer flex={1.0}/>
            <Text text="42"/>
        </Row>
    }
}
```

## 示例

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn spacer(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center}>
            <Text text="Report"/>
            <Spacer flex={1.0}/>
            <Text text="PDF" padding={7.0} background_role={ColorRole::Control}/>
        </Row>
    }
}
```

## 方法

- `width / height`(`f32`)——固定间隔的大小.
- `flex`(`f32`)——在母轴上共享自由空间.

### 固定位置

在两个 Row 元素之间使用 `width(20.0)`，或在 Column 内使用 `height(12.0)`。整组间距一致时使用 `gap`。

### 灵活的位置

一个`flex(1.0)`将按钮和标题之间推向边缘，两个灵活的间隔与平等的比例将内容集中在彼此。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.spacer)
