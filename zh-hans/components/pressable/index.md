# Pressable

让自定义内容响应按下和键盘激活。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/pressable/) · [内建实例](/playground/embed/components/pressable/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let press = on_press(|e| count.update(e, |n| n.saturating_add(1)));
    view! { <Pressable key={press} action={press} class="p-3 rounded-lg bg-control ripple">
        <Text text={format!("Press: {}", count.get())}/>
    </Pressable> }
}
```

## 示例

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn pressable(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let confirm = on_press(|e| done.update(e, |checked| !checked));
    let note = if *done.get() {
        "Verified"
    } else {
        "Press the card."
    };
    view! {
        <Pressable key={confirm} action={confirm} class="p-3 bg-accent-soft rounded-lg ripple">
            <Text text={note}/>
        </Pressable>
    }
}
```

## 方法

- `action`(`u64`)——通过指针或键盘激活.
- `enabled`(`bool`)——节点是否参与动作的处理.
- `ripple` (`Color`) — 紧迫效果的颜色. `ripple` 在主题上选择它.

### 随机内容

创建一个单击卡，其中有图像和两个签名. 如果可见的文本没有或不单标记，请通过`accessible_name`添加一个明确的名称。

### 压力和动作

处理`Press`在场景中. 按压在指标放开时确认。 旋转的父母接收开始的旋转。 对于边界和单个阶段，请连接 GestureDetector。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.pressable)
