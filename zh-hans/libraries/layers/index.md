# 浮层

让弹出层或提示框锚定控件，打开模态对话框，或将已挂载内容移入 Portal。

平台 — macOS → Windows → Web.

弹层根据锚点和窗口边界选择位置。模态框将 Tab 焦点保留在内部，关闭时恢复原焦点。

使用稳定的 `GlobalId` 在同一窗口内移动已挂载内容。输入比较结果相等时，`Scope::render_retained` 复用已渲染的子树。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate-gallery
```

在 Layers 中，点击“移动编辑器”,然后检查文本和计算器是否保存。

## JSX

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

## 使用量

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={8.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Inline / portal"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

## Rust API

### 奥威尔

- [`Dialog`](/api/rust/ffcrate/struct.Dialog.html) 焦距有限的模态层.
- [`Popup`](/api/rust/ffcrate/struct.Popup.html) - 主播旁边的弹出层.
- [`Popover`](/api/rust/ffcrate/struct.Popover.html) - 带头的绑定面板.
- [`Tooltip`](/api/rust/ffcrate/struct.Tooltip.html) - 瞄准或指向时的提示.

### 转移和部署

- [`Portal`](/api/rust/ffcrate/struct.Portal.html) 在树上或单独一层上挂结.
- [`GlobalId`](/api/rust/ffcrate/struct.GlobalId.html) 同一窗口的父母之间组件的身份.
- [`Placement`](/api/rust/ffcrate/enum.Placement.html) 相对于主播的面板首选位置.
- [`Scope::render_retained`](/api/rust/ffcrate/hooks/struct.Scope.html#method.render_retained) 将计算出的视图保存在合适的输入处.

## 限制

- 一个 GlobalId 符合窗口中的一个活跃的副本，在移动时保留节点类型和明确的密钥。
