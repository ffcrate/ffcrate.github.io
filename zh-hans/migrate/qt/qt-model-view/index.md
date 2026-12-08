# Qt 型号/View → FFCrate

API 和标准 —— 部分覆盖率

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `QAbstractItemModel, QModelIndex, delegate` | 表格、标识和单元格编辑器 |
| `QSortFilterProxyModel, dataChanged` | 可见线和use_memo的快照 |

## 移植步骤

将持久模式索引附加到ID,角色附加到DTO字段. 各位代表通过计算衍生字符串来想象节点,过滤和排序.

### 模式、代表和编辑

访问记录从QModelIndex翻译到模型ID,格式化 - 到列层.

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

用活动选择排序表格.

[示例参考](/zh-hans/libraries/table/)

### 数据排序、过滤和更改

打开数据版本, 依次排序和过滤。 在更新行后, 重新计算正确的投影 。

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**检查修改**

更改字符串排序的值.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

重新排序、 上下文菜单、 插入行和过滤编辑后检查选择 。

## FFCrate 支持的功能

代理模型和拖动模型之间需要自己的规则.

[FFCrate 文档](/zh-hans/libraries/table/) · [主要来源](https://doc.qt.io/qt-6/model-view-programming.html)
