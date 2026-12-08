# Switch

打开或关闭设置，并提供当前开关状态。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/switch/) · [内建实例](/playground/embed/components/switch/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let sounds = use_state(|| true);
    let toggle = on_press(|e| sounds.update(e, |value| !value));
    view! { <Switch key={toggle} action={toggle} label="The sound of notifications" checked={*sounds.get()}/> }
}
```

## 示例

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn switch(cx: &mut Scope<'_>) -> Node {
    let enabled = use_state(|| true);
    let toggle = on_press(|e| enabled.update(e, |value| !value));
    view! {
        <Column align={Align::Center}>
            <Switch key={toggle} action={toggle} label="Automotive Update" checked={*enabled.get()}/>
        </Column>
    }
}
```

## 方法

- `new`(`(U64, U64, text and bool)`)——密钥,动作,签名和状态开启.
- `enabled`(`bool`)——允许您更改设置.

### 即时调整

使用“显示评分”等参数`Press`时，更新模型中的泡沫值，然后将设置应用到屏幕的其他部分。

### 可持续的名称

签名描述了两个位置的设置，在 DOM 值通过交换机的序列单独宣布。

[Rust API](/api/rust/ffcrate/struct.Switch.html)
