# WinUI / Windows App SDK → FFCrate 维基百科中的相关条目: 维基语录链接:名人名言 - 文学作品 - 谚语 - 谚语 - 谚语 - 谚语 - 谚语 - 谚语 - 谚语

移植一个 WinUI 窗口或页面，将 Windows 激活和打包留在宿主。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `WinUI XAML, x:Bind, ItemsRepeater` | 节点, 视图!, 行函数 |
| `AppWindow, Window, ExtendsContentIntoTitleBar` | 窗口设置和标题栏 |
| `AutomationPeer, FocusManager` | 节点和元素参考语义 |
| `AppInstance, protocol activation, Package identity` | `DeepLinks, host lifecycle, packaging` |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 元素, x: Bind 和 DataTemplate

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```xaml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            Orientation="Horizontal" Spacing="8">
  <TextBlock Text="{Binding Title}" />
  <TextBlock Text="Urgent" Visibility="{Binding BadgeVisibility}" />
</StackPanel>
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**检查修改**

Toggle the flag and keep the enclosing row identity unchanged.

### Windows, AppWindow 和标题栏

移动顶盖的位置、模式、铬和交互式区域。匹配按钮的可用性并拖放区域。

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

拖动窗口,从键盘中检查最大化/重存.

[示例参考](/zh-hans/libraries/desktop/)

### 作用、行动和重点

保存元素的作用、名称、可用动作和焦点。对于嵌入式页面,请单独检查其树与场景之间的过渡。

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

通过 UI 自动化查找字段并进行焦点动作.

[示例参考](/zh-hans/libraries/hooks/#api)

### 生命周期、激活和MSIX

处理打开和关闭的实例的激活。 将协议在所选的交付方法中注册, 并检查软件包的版本 。

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**检查修改**

为进程的两个状态打开一个链接,然后检查更新.

8,662 GitHub → WinUI 恒星截至 2026-12-04. [指标来源](https://github.com/microsoft/microsoft-ui-xaml) (中文(简体) ).

## 与 FFCrate 的比较

### 接口和操作系统

#### `WinUI / Windows App SDK`

WinUI 3提供本土的Windows控制以及Windows App SDK集成.

[项目文档](https://learn.microsoft.com/en-us/windows/apps/winui/winui3/)

#### FFCrate

FFCrate为macOS,Windows,iOS,Android和Web执行一个常见的Rust树. Windows主机连接窗口,MSIX,激活和UI自动化到现场.

[FFCrate 文档](/zh-hans/libraries/desktop/)

### 供应和外部激活

#### `WinUI / Windows App SDK`

Windows App SDK提供激活机制,并连接到包的身份.

[项目文档](https://learn.microsoft.com/en-us/windows/apps/develop/windows-integration/integrate-sharesheet-receive)

#### FFCrate

FFCrate允许一个模型执行窗口命令,接收深链接和接收Share目标数据. 系统设置仍保留在Windows的表单中.

[FFCrate 文档](/zh-hans/api/#ffcrate-share)

## 记录原有行为

寻找XAML岛屿,自定义模板,AppInstance,MSIX激活,WindowlID,并通过UIA获取可用的控制.

## 移植视图

将窗口和基本命令移动到应用程序/场景。 对于已有的本地表面, 请检查嵌入和事件传输是否从 HWND 拥有者 。

## 数据与宿主

保留数据包身份和数据格式。移动激活和共享目标,同时移动 FFCrate 树的表征和语义作用。

## 比较两个版本

运行 MSIX 更新,从Share Sheet 打开,聚焦叙述器,不同的DPI并启动二例.

[项目文档](https://learn.microsoft.com/en-us/windows/apps/winui/)

## 库与工具

- [SQLite](/zh-hans/migrate/winui/sqlite/index.md)
- [sqlite-net-pcl](/zh-hans/migrate/winui/sqlite-net/index.md)
- [社区工具. Mvvm / Maui](/zh-hans/migrate/winui/community-toolkit/index.md)
- [Windows 社区工具包](/zh-hans/migrate/winui/winui-community-toolkit/index.md)
- [微软边缘Webview2](/zh-hans/migrate/winui/webview2/index.md)
