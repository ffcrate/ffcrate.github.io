# Windows 社区工具包 FFCrate

· 部分报道

2026-12-04. 1099 GitHub 恒星. [指标来源](https://github.com/CommunityToolkit/Windows) 2026-12-04.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `AdaptiveGridView, WrapPanel, StaggeredPanel` | 视图、网格、包装和视图 |
| `Behaviors, DataGrid, SettingsCard` | `Node, Action, ffcrate-table` |

## 移植步骤

识别您使用的布局,行为,和平台特征,与节点,打字动作,以及WindowsCommand匹配,同时保持本地应用程序的绑定.

### 适应GridView, 包板和布局

移动最小卡宽度和传输规则。检查元素高度不同的复杂错交布局 。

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

当窗口缩小时,卡片移动到下一行.

[示例参考](/zh-hans/libraries/layout/)

### 行为和高级控制

行为动作在场景中明确注册. Separate table 图表和从主题和Windows 铬中选择.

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

从键盘中比较排序和执行命令.

[示例参考](/zh-hans/libraries/table/)

## 验证结果

请检查arrator,不同DPI的大小,并在多个窗口获得系统命令.

## FFCrate 支持的功能

检查您作为您的 Windows 主机的一部分所使用的每个平台特性 。

[FFCrate 文档](/zh-hans/libraries/desktop/) · [主要来源](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/)
