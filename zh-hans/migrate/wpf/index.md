# WPF — FFCrate 导弹

移植一个 XAML 视图，对照验证数据绑定、命令和校验。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `UserControl, DataTemplate, ItemsControl` | 节点, 视图!, 行函数 |
| `DataContext, ICommand, INotifyPropertyChanged` | `Scene::update, StoreSignal, Context` |
| `ResourceDictionary, Grid, Adorner` | `View, grid, ColorRole, Layer` |
| `Window, Dispatcher, AutomationPeer` | 窗口Spec、事件和节点语义 |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### XAML 和 数据模板

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```xaml
<ItemsControl xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
              ItemsSource="{Binding Orders}">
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

### 装订、 命令和查看模式

在模型中选择视图模型值,在可用性计算中选择CanExecute,在订阅中选择PropertyChanged。

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**检查修改**

用于同一型号,检查可视化功能,并使用相同的规则进行动作.

### 资源、网格和广告

将资源移动到符号和布局规则中。 Adorner 相对于项目来表示位置层。

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**检查修改**

请检查date=中的日期值 (帮助) 两个主题,DPI和框架上层的可见度.

[示例参考](/zh-hans/libraries/layout/)

### Windows、调度器和UI自动化

通过提供的主机发送窗口和命令。 单独检查角色和焦点与 Windows UI 自动化 。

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

测试冷启动, Modal 所有人, Tab 和签名读取.

[示例参考](/zh-hans/libraries/desktop/)

7,773 GitHub星等为2026-12-04. [指标来源](https://github.com/dotnet/wpf).

## 与 FFCrate 的比较

### 模型和接口

#### `WPF`

WPF将XAML模板链接到命令,并绑定在Windows上.

[项目文档](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/)

#### FFCrate

FFCrate描述了Rust中的状态和行动,然后为Windows和其他主机使用通用树. 在现场,你可以检查Testkit中的命令的响应.

[FFCrate 文档](/zh-hans/libraries/core/)

### Windows 和文档

#### `WPF`

WPF集成本土窗口,打印,和Windows桌面互动.

[项目文档](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/windows/)

#### FFCrate

FFCrate增加了自己的窗口命令,标题栏和事件控制. 共享屏幕可以通过FFCrate软件包使用系统文档,打印和接收Share目标.

[FFCrate 文档](/zh-hans/libraries/desktop/)

## 记录原有行为

删除 IDataErrorInfo , ICommand , 可观察的集合, 虚拟化面板, 调度器和自定义的 UI 自动化提供商 。

## 移植视图

将 ControlTemplate 转换为节点函数, 将表格转换为 ffcrate-table 并带有稳定的ID, 命令进行动作。 将 HWND 窗口留给旧主机, 直到您检查端口 。

## 数据与宿主

重新使用 HTTP/IPC 域名合同。 匹配视图模式订阅到场景模式。 进程间库连接在应用程序侧 。

## 比较两个版本

请检查access-date=中的日期值 (帮助) Automation UI,多屏幕DPI,制表顺序,本地化数字输入,以及大表排序.

[项目文档](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/)

## 库与工具

- [SQLite](/zh-hans/migrate/wpf/sqlite/index.md)
- [马哈普斯. Metro](/zh-hans/migrate/wpf/mahapps/index.md)
- [WinUI / Windows 应用程序 SDK](/zh-hans/migrate/wpf/winui/index.md)
- [SkiaSharp](/zh-hans/migrate/wpf/skia-sharp/index.md)
- [sqlite-net-pcl](/zh-hans/migrate/wpf/sqlite-net/index.md)
- [社区工具. Mvvm / Maui](/zh-hans/migrate/wpf/community-toolkit/index.md)
- [微软边缘Webview2](/zh-hans/migrate/wpf/webview2/index.md)
