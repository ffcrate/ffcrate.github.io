# WinUI / Windows App SDK → FFCrate 维基百科中的相关条目: 维基语录链接:名人名言 - 文学作品 - 谚语 - 谚语 - 谚语 - 谚语 - 谚语 - 谚语 - 谚语

SDK 需要适配器

8,662 GitHub → WinUI 恒星截至 2026-12-04. [指标来源](https://github.com/microsoft/microsoft-ui-xaml) (中文(简体) ).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `AppWindow, TitleBar, DesktopWindowXamlSource` | 窗口设置和标题栏 |
| `DependencyProperty, AutomationPeer` | 节点、属性和语义动作 |

## 移植步骤

将必要的 XAML 控制和处理器移动到场景中。 保存 AppInstance, MSIX, 通知和平台 HWND 集成在共同绑定中 。

### 窗口和铬

传输拖动区域和窗口命令。 XAML 群島使用您自己的输入保存一个单独的本地表面 。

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

检查在显示之间拖放和缩放.

[示例参考](/zh-hans/libraries/desktop/)

### 控制和自动化软件

指定 FFCrate 的名称、作用和适当的命令。强制的重点领域操作是通过 Eument Ref 进行的。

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

删除项目后检查描述器并聚焦.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

请检查access-date=中的日期值 (帮助) Share Target and Deep Link at Cold Start, Narrator, DPI, Full Screen Mode. 星洲网.

## FFCrate 支持的功能

Windows系统 API 使用主机带宽. WinUI 控制和 XAML 岛屿不导入.

[FFCrate 文档](/zh-hans/libraries/desktop/) · [主要来源](https://learn.microsoft.com/en-us/windows/apps/winui/)
