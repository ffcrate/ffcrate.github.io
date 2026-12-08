# Popover

在锚点旁显示带标题和交互内容的面板。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/popover/) · [内建实例](/playground/embed/components/popover/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, content: Node) -> Node {
    let id = GlobalId::new(cx.action("summary"));
    view! { <Popover id={id} anchor={anchor} label="Project summary">{content}</Popover> }
}
```

## 示例

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn popover(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let trigger = on_press(|e| open.update(e, |value| !value));
    let dismiss = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Popover id={GlobalId::new(29)} anchor={trigger} label="Project Atlas" on_dismiss={dismiss}>
                <Text text="87 items completed"/>
            </Popover>
        }
    });
    view! {
        <View class="items-center">
            <Button key={trigger} action={trigger} label="Project details" />
            {layer}
        </View>
    }
}
```

## 方法

- `new`(`(GlobalId, key, name and other words Node`)——自传,主播,名称和内容.
- `placement`(`Placement`)——党对锚.
- `on_dismiss`(`u64`)——要求关闭面板.

### 记录旁边的细节

在按钮旁显示一个简短的概要或相关的动作。 给面板一个标题和紧凑的内容 。

### 层的状态

保持在场景中打开状态并按行动 Popover 删除`on_dismiss` 使用 Dialog 来确认需要回复的答案。

[Rust API](/api/rust/ffcrate/struct.Popover.html)
