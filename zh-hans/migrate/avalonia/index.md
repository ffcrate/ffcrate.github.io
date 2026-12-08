# Avalonia → FFCrate (英语).

移植页面的 XAML 绑定和资源样式，再在各桌面目标上验证。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `.axaml, DataTemplate, UserControl` | 节点, 视图!, 组装功能 |
| `ReactiveCommand, WhenAnyValue` | `use_effect, State, StoreSignal` |
| `Styles, :pointerover, Grid` | 查看, 类!, 颜色角色 |
| `ApplicationLifetime, TopLevel` | 窗口Spec, 平台适配器 |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### AML、模板和控件

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```xaml
<ItemsControl xmlns="https://github.com/avaloniaui" ItemsSource="{Binding Orders}">
  <ItemsControl.ItemTemplate>
    <DataTemplate><TextBlock Text="{Binding Title}"/></DataTemplate>
  </ItemsControl.ItemTemplate>
</ItemsControl>
```

`order_rows.rs`

```rust
use ffcrate::{Node, view};

fn orders(rows: &[(u64, &str)]) -> Node {
    let rows = rows
        .iter()
        .map(|&(id, title)| view! { <Text key={id} text={title}/> });
    view! { <View>{rows}</View> }
}
```

**检查修改**

Reorder two records with the same title and check that their identities stay distinct.

### 反应UI和团队

确定您看到的图像, 命令的资格, 以及清理的时间。 仅在您更改源头后才按下更新 。

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**检查修改**

检查两个订阅,离开时发布一个.

[示例参考](/zh-hans/libraries/hooks/#api)

### 样式、伪类和缩进

将选择器替换为明确的选项和类。对于颜色,请使用语义角色来保存主题。

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**检查修改**

检查徘徊,焦点和系统更改光线主题.

[示例参考](/zh-hans/libraries/theme/)

### 窗口主机和平台矩阵

将启动部署到有效的 FFCrate 主机。 在切换前, 请检查系统特性、 DPI 和目标OS 上的访问支持 。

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

检查儿童窗口和剩余活动主实例的关闭情况.

[示例参考](/zh-hans/libraries/desktop/)

2026-12-04. [指标来源](https://github.com/AvaloniaUI/Avalonia)时的GitHub星等为31,912等.

## 与 FFCrate 的比较

### 在不同的主机上标注

#### `Avalonia`

Avalonia使用XAML,主锚和模板用于跨平台UI.

[项目文档](https://docs.avaloniaui.net/)

#### FFCrate

FFCrate描述了Rust函数和宏视图的呈现方式!,将模型和主机分开. Web主机输出语义DOM元素用于同一个节点.

[FFCrate 文档](/zh-hans/libraries/core/)

### A. 开幕和搬迁状况

#### `Avalonia`

Avalonia通过模板和属性将屏幕状态和儿童视图链接起来.

[项目文档](https://docs.avaloniaui.net/docs/basics/data/data-binding/)

#### FFCrate

在FFCrate中,您可以通过路由实例存储状态,一个带有GlobalId的单独编辑器可以在层和内置标记之间移动.

[FFCrate 文档](/zh-hans/components/portal/)

## 记录原有行为

标出样式/定时控制,IDataTemplate,调度器和Linux,macOS,Windows,iOS,Android,Web平台.

## 移植视图

将 ViewModel 转换为快照和动作,资源词典变为符号。将列表/菜单转换为节点。为实际的项目平台选择一个试点主机。

## 数据与宿主

使ReactiveUI和系统服务的界限清晰,必要时将C#代码留在协议后面,并商定斯基亚扩展及其测试标准.

## 比较两个版本

比较焦点 traversal 和剪贴板,文本输入和UI在本地主机和网络主机上分别拍摄.

[项目文档](https://docs.avaloniaui.net/)

## 库与工具

- [ReactiveUI](/zh-hans/migrate/avalonia/reactiveui/index.md)
- [SkiaSharp](/zh-hans/migrate/avalonia/skia-sharp/index.md)
- [社区工具. Mvvm / Maui](/zh-hans/migrate/avalonia/community-toolkit/index.md)
- [FluentAvalonia](/zh-hans/migrate/avalonia/fluentavalonia/index.md)
- [微软边缘Webview2](/zh-hans/migrate/avalonia/webview2/index.md)
- [Wayland / Linux 桌面](/zh-hans/migrate/avalonia/wayland/index.md)
