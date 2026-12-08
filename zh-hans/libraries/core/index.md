# FFCrate 核心

根据状态构建场景，处理操作，并在原生 Canvas 或浏览器 DOM 中渲染树。

平台 — macOS → Windows → Web.

`Scene::view` 根据模型构建节点树。宿主将输入转给 `Scene::update`，执行窗口命令并渲染新树。

保持节点键稳定，以保留焦点、滚动位置和编辑状态。核心支持带有 `alloc` 的 `no_std`。嵌入式开发板需要提供输入和绘制的宿主。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate --example counter
```

在打开的窗口中，点击“增加”。在场景中，值会改变，主机将显示新的树。

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let advance = on_press(|event| {
        let count = event.model.number("count").saturating_add(1);
        event.model.set("count", count.to_string());
    });
    let count = cx.model().number("count");

    view! {
        <Column gap={12.0}>
            <Text font_size={20.0} bold={true} text={format!("Completed tasks: {count}")}/>
            <Button key={advance} action={advance} label="Complete task"/>
        </Column>
    }
}
```

## 使用量

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let advance = on_press(|event| {
        let count = event.model.number("count").saturating_add(1);
        event.model.set("count", count.to_string());
    });
    let count = cx.model().number("count");

    view! { <Button key={advance} action={advance} label={format!("Add item · {count}")}/> }
}
```

## Rust API

### 场景与状态

- [`Scene`](/api/rust/ffcrate/trait.Scene.html) 构建一个树,应用动作,并接收生命周期事件.
- [`Model`](/api/rust/ffcrate/struct.Model.html) 存储组装组件的值和状态.
- [`View`](/api/rust/ffcrate/struct.View.html) 确定树的窗口和路径。
- [`Action`](/api/rust/ffcrate/struct.Action.html) 交付事件类型,目标密钥,值和坐标.

### 乌兹和否认

- [`Node`](/api/rust/ffcrate/struct.Node.html) 文本,容器或交互元素的节点.
- [`Ui`](/api/rust/ffcrate/struct.Ui.html) 测量木材,加工输入和通过Canvas提取.
- [`Canvas`](/api/rust/ffcrate/trait.Canvas.html) 由主机执行的绘图合同.

## 限制

- 在您的密钥中，请在窗口内选择独特的值. 密钥和操作识别器有不同的目的。
