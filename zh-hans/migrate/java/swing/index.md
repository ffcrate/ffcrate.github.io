# 挥动/AWT → FFCrate

UI-tulkit − 部分涂层

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `JFrame, JPanel, JButton, ActionListener` | `WindowSpec, Node, Button, Action` |
| `JTable, TableModel, TableRowSorter` | ffcrate-table、行标识和常用过滤器 |

## 移植步骤

将 JFrame/ JPanel 和布局管理器替换为应用程序和视图。 保存动作倾听器、 表格模式和文档倾听器, 并离开 UI 环路 。

### JFrame,小组讨论和活动

保存动作命令和大小化行为。 一个干净的模型处理器与构建节点分开工作 。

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

检查事件后的短调, Enter, 以及修改过的文本.

### 表格、 渲染器、 分拣器

传输排序和选择,然后是单元格编辑器。将生成的表格位置转换为数据区域记录ID。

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

排序表格并在选中的行上执行操作 。

[示例参考](/zh-hans/libraries/table/)

## 验证结果

比较表格编辑,焦点,菜单快捷键,文件对话框,以及模式窗口关闭.

## FFCrate 支持的功能

Swing L&F, AWT 端点和预建的 Linux 主机不便携带.

[FFCrate 文档](/zh-hans/libraries/desktop/) · [主要来源](https://docs.oracle.com/javase/tutorial/uiswing/)
