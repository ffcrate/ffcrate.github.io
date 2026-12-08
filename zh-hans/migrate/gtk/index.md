# GTK — FFCrate 电源

移植一个 GTK 视图并检查操作、键盘焦点和列表选择。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `GtkBuilder, GtkWidget, GSignal` | `View, Rust Node, Action` |
| `GLib MainContext, Idle, GTask` | 工作间和团队线路 |
| `GListModel, GtkListItemFactory, SelectionModel` | VirtualRows, 记录密钥 |
| `AdwApplicationWindow, GtkSettings` | `WindowSpec, ColorRole, host adapter` |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 部件、属性和信号

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```rust
use gtk4 as gtk;
use gtk::prelude::*;

fn order_row(title: &str, urgent: bool) -> gtk::Box {
    let row = gtk::Box::new(gtk::Orientation::Horizontal, 8);
    row.append(&gtk::Label::new(Some(title)));
    if urgent { row.append(&gtk::Label::new(Some("Urgent"))); }
    row
}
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

### 主连接和同步

保存原生适配器在其周期中的寿命,桥通过一个专用事件将结果传送到场景.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**检查修改**

在任务完成前关闭窗口, 检查是否取消 。

[示例参考](/zh-hans/libraries/hooks/#api)

### ListView, 工厂和选择

单独改写线厂和选型.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**检查修改**

排序时,会突出显示相同的记录,滚动仍然在新范围内.

[示例参考](/zh-hans/components/virtual-rows/)

### Libadwaita, 主题和主机

移动符号和大小, 检查目标平台的系统主机。 对于所需的 Linux 集成, 请安排一个边界和事件循环验证 。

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

在支持的主机上,切换主题并重复窗口大小测试.

[示例参考](/zh-hans/libraries/theme/)

1,719 GitHub → GTK 镜像恒星,位于2026-12-04. [指标来源](https://github.com/GNOME/gtk)

## 与 FFCrate 的比较

### 界面发展

#### `GTK`

GTK使用GObject属性和信号,布局和系统事件周期.

[项目文档](https://docs.gtk.org/gtk4/)

#### FFCrate

FFCrate从已键入的Rust节点中构建了本地窗口或DOM. 系统任务属于主机,屏幕的顺序可以在不使用Testkit中的OS的情况下复制.

[FFCrate 文档](/zh-hans/libraries/core/)

### 适应性组件

#### `GTK`

Libadwaita用特定的视觉常规构建适应性的GTK屏幕.

[项目文档](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/)

#### FFCrate

FFCrate 将主题,布局和弹出层合并为共同组件,当您将屏幕从桌面转移到移动或浏览器主机时,有一组符号有效.

[FFCrate 文档](/zh-hans/libraries/theme/)

## 记录原有行为

识别 GObject 属性, 动作, .ui/. gresource, GLib 主上下文, 和 Wayland/X11/ 门户依赖性 。

## 移植视图

对于飞行员,使用一个FFCrate - 支持的主机,重写容器,信号,和ListModel. web 飞行员可以在传输过程中将GTK产品保存到Linux.

## 数据与宿主

重置所有者事件的订阅。 在移动屏幕时, 将系统注册和 Linux 设置从同一进程保存起来 。

## 比较两个版本

比较双向编辑, a11y 用于上市, 文件拾取器和重启工作. On Linux, 固定依赖主机的要求.

[项目文档](https://docs.gtk.org/gtk4/)

## 库与工具

- [剧作家](/zh-hans/migrate/gtk/playwright/index.md)
- [SQLite](/zh-hans/migrate/gtk/sqlite/index.md)
- [GStreamer](/zh-hans/migrate/gtk/gstreamer/index.md)
- [gtk-rs](/zh-hans/migrate/gtk/gtk-rs/index.md)
- [GLib / G对象](/zh-hans/migrate/gtk/glib/index.md)
- [维吾尔人民](/zh-hans/migrate/gtk/libadwaita/index.md)
- [Wayland / Linux 桌面](/zh-hans/migrate/gtk/wayland/index.md)
