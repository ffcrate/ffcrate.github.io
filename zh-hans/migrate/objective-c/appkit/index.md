# 应用程序 → FFCrate

SDK 需要适配器

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `NSWindow, NSWindowController, NSMenu` | `WindowSpec, TitleBar, ContextMenu` |
| `target/action, becomeFirstResponder` | 事件动作, 元素参考 |

## 移植步骤

先将标签, NSWindow 和菜单保存到主机. 重新描述节点响应链, 并在检查后将系统命令转移到应用程序/ WindowCommand 。

### 窗口、工具栏和菜单

解析 AppKit 染色体和内容。 请检查本地菜单、 激活模型和多窗口 。

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**检查修改**

将焦点移到窗口之间,并从上下文菜单调用命令.

[示例参考](/zh-hans/libraries/desktop/)

### 响应链和第一响应器

将范围界定动作链接到窗口。 聚焦将主机代理到节点密钥 。

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**检查修改**

在孩子窗口关闭后,焦点返回到母窗口.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

检查 Cmd 快捷键、 拖曳类型、 多个 DPI 屏幕和窗口关闭, 并使用活动系统对话框 。

## FFCrate 支持的功能

第三方NSView,文档工作流程,以及AppKit绑定要求绑定.

[FFCrate 文档](/zh-hans/libraries/desktop/) · [主要来源](https://developer.apple.com/documentation/appkit)
