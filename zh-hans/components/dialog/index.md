# Dialog

将键盘焦点保留在模态框内，关闭后还给触发控件。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/dialog/) · [内建实例](/playground/embed/components/dialog/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, shown: bool, confirm: u64) -> Node {
    if shown {
        view! {
            <Dialog id={GlobalId::new(cx.action("finish"))} title="Complete the task?">
                <Button key={confirm} action={confirm} label="Complete."/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    }
}
```

## 示例

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

## 方法

- `new`(`GlobalId Title and content`)——将模式栏设为中心,并将标题作为名称.
- `on_dismiss`(`u64`)——关闭请求的效果.
- `dismiss_on_outside`(`bool`)——允许您通过点击背景来关闭对话框.

### 简短或简短的形式

给对话一个具体的标题和两个可理解的命令. 打开它从`Scene::update`。 保存，取消和关闭改变一个状态值在模型。

### 焦点和背景

开放对话保持键盘焦点在模块层内，关闭后，焦点返回打开的元素，处理`on_dismiss`以关闭逃避。

[Rust API](/api/rust/ffcrate/struct.Dialog.html)
