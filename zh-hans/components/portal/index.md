# Portal

把已挂载内容移到同一个窗口的层，借助稳定的 GlobalId 保留状态。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/portal/) · [内建实例](/playground/embed/components/portal/)

## JSX

```rust
use ffcrate::{GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, floating: bool, editor: Node) -> Node {
    let id = GlobalId::new(cx.action("editor"));
    let layer = floating.then(|| Layer::anchored(anchor, Placement::Below));
    view! { <Portal id={id} layer={layer}>{editor}</Portal> }
}
```

## 示例

```rust
use ffcrate::{Align, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn portal(cx: &mut Scope<'_>) -> Node {
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));
    view! {
        <Column align={Align::Center} gap={12.0}>
            <Button key={move_it} action={move_it} label="Moving the field"/>
            <Portal id={GlobalId::new(34)} layer={layer}>
                <Input key={33} width={205.0} placeholder="Blackness at transfer"/>
            </Portal>
        </Column>
    }
}
```

## 方法

- `new`(`(GlobalId, impl Into<Node>)`)——便携式亚树标识和内容.
- `layer`(`Layer`)——在预定位置层输出.
- `Layer::anchored / Layer::centered`(`(u64, Placement) / ()`)——相对于窗口的锚或中心位置定位.

### 现有编辑器的转让

输入黑暗，将它移动到层和逆转。 保持相同的`GlobalId`和钥匙在底部. 现在创建的场景哪个分支 Portal 可以改变。

### 身份界限

一个`GlobalId`标志着窗口中的一个模拟的木头，在图中选择一个提取地点`Layer::anchored`将提取内容与<unk>联系起来，而`Layer::centered`将其放在中心。

[Rust API](/api/rust/ffcrate/struct.Portal.html)
