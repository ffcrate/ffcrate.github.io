# Qt / QML → FFCrate 数据

用 JSX 重建 Qt 视图前，记录其模型、排序和选择行为。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Item, property, signal, Connections` | 节点、状态和行动 |
| `anchors, RowLayout, ColumnLayout` | 视图、弹性、网格和限制 |
| `QAbstractItemModel, dataChanged, QML delegate` | ffcrate-table, ID字符串, 可见的记录 |
| `QThread, queued signal, Job` | 工作列表、主机和打印信件 |
| `Qt Multimedia, QWindow, platform plugin` | 系统包、 窗口Spec、 主机能力 |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### QML 树、 属性和信号

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```qml
import QtQuick
import QtQuick.Layouts

RowLayout {
    required property string title
    required property bool urgent
    Text { text: parent.title }
    Text { visible: parent.urgent; text: "Urgent" }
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

### 锁定、布局和演示文稿

将定位锚与跨悬锚,大小和凹陷分开,将复合锚重新组装成组.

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

调整窗口大小并启用缩放.

[示例参考](/zh-hans/libraries/layout/)

### 示范表格和代表

淡化字符串数据、单元格视图和更改通知。将排序和过滤发送到测试部分。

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

在不丢失活动字符串和过滤器的情况下更新一个供应商.

[示例参考](/zh-hans/libraries/table/)

### 流和队列连接

计算代码取自它拥有的数据。请注意哪些对象留在图形用户界面流上,以及生产者何时结束。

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

确认在处理过程中取消和关闭窗口的可能性.

[示例参考](/zh-hans/libraries/hooks/#api)

### 系统模块、窗口和目标操作系统

建立目标操作系统和操作矩阵。首先检查真实主机的渲染、键盘和多媒体。

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**检查修改**

在每个主机上运行一个场景,包括没有可用的特性.

3,134颗恒星 GitHub → Qt Base 位于 2026-12-04. [指标来源](https://github.com/qt/qtbase) ⁇ ⁇ .

## 与 FFCrate 的比较

### 版式和型号

#### `Qt / QML`

Qt快速链接 QML 绑定和 C++/QObject 模型. Qt 部件使用它的控制和模型.

[项目文档](https://doc.qt.io/qt-6/qtquick-index.html)

#### FFCrate

在FFCrate中,Rust节点和Action将视图与打字模型直接链接,Scene可以在原主机和语义DOM上发布.

[FFCrate 文档](/zh-hans/libraries/core/)

### 表格和报告

#### `Qt / QML`

Qt Model/View链接模式,代表及细胞代表.

[项目文档](https://doc.qt.io/qt-6/model-view-programming.html)

#### FFCrate

FFCrate表格接受打字列和稳定的字符串键,时间段,过滤器,选择可以由共享场景中单个情景来验证.

[FFCrate 文档](/zh-hans/libraries/table/)

## 记录原有行为

清单 QObject 寿命、 QAbstract 项目模型、 QML 绑定、 Qt 快速场景图和 C++ 模块。 请指定 Linux/ 嵌入位置 。

## 移植视图

将 QML 项目和 QWidget 替换为 View/ Node。 信号/ 片段匹配动作和快照, 视觉状态为样式和过渡。 在过渡阶段留下一个带有专门表面的现有主机 。

## 数据与宿主

保存 SQLite 配置和 schema。 对于 C++ 库, 请在接收应用程序中使用您自己的 ABI C 窄边框并输入信件 。

## 比较两个版本

比较排序和代表,热键,系统IME,屏幕阅读器和运行的平台在删除前一个主机之前.

[项目文档](https://doc.qt.io/qt-6/qtqml-index.html)

## 库与工具

- [GStreamer](/zh-hans/migrate/qt/gstreamer/index.md)
- [Qt 快速/ QML 数据](/zh-hans/migrate/qt/qt-quick/index.md)
- [Qt 多媒体](/zh-hans/migrate/qt/qt-multimedia/index.md)
- [嵌入式斯林特 / 嵌入式绘图](/zh-hans/migrate/qt/embedded/index.md)
- [Qt 图表](/zh-hans/migrate/qt/qt-graphs/index.md)
- [Qt 模型/视频](/zh-hans/migrate/qt/qt-model-view/index.md)
- [Qt SQL 组合键](/zh-hans/migrate/qt/qt-sql/index.md)
- [Wayland / Linux 桌面](/zh-hans/migrate/qt/wayland/index.md)
