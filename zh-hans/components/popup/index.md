# Popup

在作为锚点的控件旁打开轻量弹层。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/popup/) · [内建实例](/playground/embed/components/popup/)

## JSX

```rust
use ffcrate::{GlobalId, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, shown: bool) -> Node {
    if shown {
        view! {
            <Popup id={GlobalId::new(cx.action("popup"))} anchor={anchor} placement={Placement::Below}>
                <Text text="Data ready."/>
            </Popup>
        }
    } else {
        view! { <Spacer/> }
    }
}
```

## 示例

```rust
use ffcrate::{ColorRole, GlobalId, Node, component, hooks::Scope, view};

#[component]
fn popup(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let trigger = on_press(|e| open.update(e, |value| !value));
    let dismiss = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| view! {
        <Popup id={GlobalId::new(28)} anchor={trigger} on_dismiss={dismiss}>
            <Text text="Design · Research · Writing" padding={12.0} background_role={ColorRole::Surface}/>
        </Popup>
    });
    view! {
        <View class="items-center">
            <Button key={trigger} action={trigger} label="Categories" />
            {layer}
        </View>
    }
}
```

## 方法

- `new`(`(GlobalId, u64, impl Into<Node>)`)——稳定层ID,锚键和内容.
- `placement`(`Placement`)——首选侧板放置.
- `on_dismiss / pass_through_on_outside`(`u64 / bool`)——关闭动作和对外的集合传输.

### 锚定到元素

保存按钮密钥并显示 Popup 在启动时. 位置计算为窗口可见区域。 在示例中，选择侧面并打开层。

### 关闭和外部点击

处理 `on_dismiss`，以便按 Escape 或点击浮层外部时从树中移除浮层。`pass_through_on_outside(true)` 允许同一次点击触发旁边的元素。

[Rust API](/api/rust/ffcrate/struct.Popup.html)
