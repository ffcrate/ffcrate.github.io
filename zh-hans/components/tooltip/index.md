# Tooltip

控件悬停或获得键盘焦点时显示简短提示。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/tooltip/) · [内建实例](/playground/embed/components/tooltip/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64) -> Node {
    let id = GlobalId::new(cx.action("tooltip"));
    view! { <Tooltip id={id} anchor={anchor} text="Production in sheets"/> }
}
```

## 示例

```rust
use ffcrate::{Align, GlobalId, Node, hooks::Scope, view};

fn tooltip(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column align={Align::Center}>
            <Button key={31} action={0} label="DT"/>
            <Tooltip id={GlobalId::new(32)} anchor={31} text="Time spent on this task"/>
        </Column>
    }
}
```

## 方法

- `new` (`(GlobalId, u64, impl Into<String>)`) — Tip ID, 锚键和文本.
- `Node::key`(`u64`)——一个稳定,明确的密钥传递给锚.

### 简短的补充提示

将 Tooltip 连接到按钮键，以解释操作或测量单元。 填写表格所需的指示，请在可见`Field::help`中放置。

### 开启的途径

指示指标或通过键盘转换焦点使用 Popover 按钮和链接的互动内容。

[Rust API](/api/rust/ffcrate/struct.Tooltip.html)
