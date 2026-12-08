# egui – FFCrate (英语:FDOC0X).

把一个即时模式面板移植到场景，用显式操作和稳定的控件键表示交互。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Ui::vertical, ui.label, response.clicked` | 节点, Scene::view 和场景 :: 更新 |
| `Id, Memory, persistent state` | Scope::use_state 和稳定键 |
| `CentralPanel, Grid, ScrollArea` | `View, ScrollView, ffcrate-table` |
| `Painter, Shape, paint callback` | `Vector/Canvas, ffcrate-graphics` |
| `eframe::App, winit Window, EventLoop` | 桌面: 应用程序和窗口Spec |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 人员建设和明确节点

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```rust
fn counter(ui: &mut egui::Ui, count: &mut u32) {
    ui.label(format!("Count {count}"));
    if ui.button("Add").clicked() { *count = count.saturating_add(1); }
    if ui.button("Reset").clicked() { *count = 0; }
}
```

`two_button_counter.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter_with_reset(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count.saturating_add(1)));
    let reset = on_press(|e| count.set(e, 0));
    view! {
        <View>
            <Text text={format!("Count {}", count.get())}/>
            <Button action={add} label="Add"/>
            <Button action={reset} label="Reset"/>
        </View>
    }
}
```

**检查修改**

Press Add twice, then Reset. The counter shows 2 and then 0.

### 状况和识别资料

选择工具和常数参数的状态。将时间值存储在“范围”中。保存图像以恢复格式。

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**检查修改**

复制面板并检查实例的独立状态.

[示例参考](/zh-hans/libraries/hooks/#api)

### 面板、 卷轴和表格

移动面板的边界、行的高度和排序状态。大表格由可见的行和滚动来判断。

`table.rs`

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Date, DateRange, Table};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let single_day = use_state(|| false);
    let filter = on_press(|e| single_day.update(e, |value| !value));
    let at = |day| Date::new(2026, 11, day).unwrap();
    let rows = [(1_u64, at(20), 880_u32), (2, at(21), 720), (3, at(22), 946)];
    type Row = (u64, Date, u32);
    let columns = |project: fn(&Row) -> Node, output: fn(&Row) -> Node| {
        [
            Column::new("project", "Project", Track::Pixels(90.0), project),
            Column::new("total", "Completed", Track::Fr(1.0), output),
        ]
    };
    let end = if *single_day.get() {
        "2026-11-20"
    } else {
        "2026-11-22"
    };
    let range = DateRange::parse("2026-11-20", end).unwrap();
    let count = rows.iter().filter(|row| range.contains(row.1)).count();
    let caption = format!("Entries in period: {count}");

    let columns = columns(
        |row| view! { <Text text={format!("№{}", row.0)}/> },
        |row| view! { <Text text={format!("{} items", row.2)}/> },
    );
    view! {
        <Column gap={8.0}>
            <Text text={caption}/>
            <Button key={filter} action={filter} label="One day / three days"/>
            <Table key={25} label="Projects" columns={&columns} rows={&rows} row_id={|row| row.0}
                   period={(range, |row| row.1)} height={140.0}/>
        </Column>
    }
}
```

**检查修改**

修改窗口的宽度,用活动过滤器排序表格.

[示例参考](/zh-hans/libraries/table/)

### 绘图和自有区域

将图标和静态几何与 GPU 通道分开翻译。如果调回符绘制 wgpu 纹理,则设计一个具有清晰生命周期的主机表面。

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**检查修改**

比较DPI的尺度,并将提取成本与数据计算区分开来. .

[示例参考](/zh-hans/components/icon/)

### 嵌入、窗口和事件

设置事件环路所有者、 DPI 源和窗口状态。 在另一个窗口主机上, 在替换前检查平台支持 。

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

滚动,恢复和打开第二个窗口,并有正确的名称和焦点.

[示例参考](/zh-hans/libraries/desktop/)

32,637 GitHub 恒星,位于2026-12-04. [指标来源](https://github.com/emilk/egui) (中文(简体) ).

## 与 FFCrate 的比较

### 接口生命周期

#### `egui`

egui 以即时模式构建 UI , 并将部件的内部内存与其 Id 连接 。

[项目文档](https://github.com/emilk/egui)

#### FFCrate

FFCrate组织密钥,可编辑状态和保存树的生命周期,例如编辑器通过Portal传输时保留状态和焦点.

[FFCrate 文档](/zh-hans/components/portal/)

### 浏览器界面

#### `egui`

egui 使用 eframe 在本地或网络环境中运行应用程序。

[项目文档](https://docs.rs/eframe/latest/eframe/)

#### FFCrate

FFCrate可以制作语义HTML,水合DOM,并使用浏览器格式. 一個故事目錄把特定的场景与一个本土主机连接起来.

[FFCrate 文档](/zh-hans/libraries/web/)

## 记录原有行为

查找所有 Id 源,帧输入依赖,手动涂料调用,egui:::Memory,和Ctrl/Command 监听.

## 移植视图

将中板板和侧板板板重写为稳定的 View/CollapsibleSidebar,廊廊为FlashList,用于Canvas层的绘图,拆解形状,裁剪,坐标和命中测试.

## 数据与宿主

保存序列化数据, 并将重绘负载放入独立事件槽。 不要将域模型存储在时间响应或当前字符串索引中 。

## 比较两个版本

比较键盘,DPI和窗口在转发,平整一个大图形以及更新后恢复保存的数据时.

[项目文档](https://github.com/emilk/egui)

## 库与工具

- [维基月球](/zh-hans/migrate/egui/wgpu/index.md)
- [旋转](/zh-hans/migrate/egui/winit/index.md)
- [embedded-graphics](/zh-hans/migrate/egui/embedded-graphics/index.md)
- [里弗语Name](/zh-hans/migrate/egui/rive/index.md)
- [egui_plot](/zh-hans/migrate/egui/egui-plot/index.md)
- [电子框架](/zh-hans/migrate/egui/eframe/index.md)
- [egui_extras](/zh-hans/migrate/egui/egui-extras/index.md)
- [嵌入式斯林特 / 嵌入式绘图](/zh-hans/migrate/egui/embedded/index.md)
