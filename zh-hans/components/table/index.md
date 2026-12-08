# Table

用带类型的列显示记录，支持排序、选行和日期范围筛选。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/table/) · [内建实例](/playground/embed/components/table/)

使用的图书馆为ffcrate-table.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_table::{Column, Table};

#[component]
fn example(cx: &mut Scope<'_>, columns: &[Column<(u64, String)>], rows: &[(u64, String)]) -> Node {
    let key = cx.action("results");
    view! { <Table key={key} label="Activity" columns={columns} rows={rows} row_id={|row| row.0}/> }
}
```

## 示例

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Sort, Table};

#[component]
fn table(cx: &mut Scope<'_>) -> Node {
    let sorting = knob(cx, "table", "sort").to_owned();
    let count = knob(cx, "table", "rows").parse::<u64>().unwrap_or(6);
    let ascending = use_state(|| true);
    let observed = use_state(String::new);
    let direction = if *observed.get() == sorting {
        *ascending.get()
    } else {
        sorting != "desc"
    };
    let reorder = on_press(|e| {
        observed.set(e, sorting.clone());
        ascending.set(e, !direction);
    });
    let data: Vec<_> = (1..=count)
        .map(|id| (id, (720 + id * 233 % 524) as i32))
        .collect();
    let columns = [
        Column::new(
            "project",
            "Project",
            Track::Pixels(76.0),
            |row: &(u64, i32)| {
                view! { <Text text={format!("№{}", row.0)}/> }
            },
        ),
        Column::new("run", "Completed", Track::Fr(1.0), |row: &(u64, i32)| {
            view! { <Text text={row.1.to_string()}/> }
        })
        .sortable(reorder, |a, b| a.1.cmp(&b.1)),
    ];
    let sort = Sort {
        column: "run",
        ascending: direction,
    };
    view! {
        <Table key={15} label="Projects" columns={&columns} rows={&data}
               row_id={|row| row.0} height={130.0} sort={Some(sort)}/>
    }
}
```

## 方法

- `new`(`key, name, &[Column<T>], &[T], fn(&T) → u64`)——使用属于场景的数据和标识符.
- `sort`(`Option<Sort>`)——活动列和排序方向.
- `period`(`(DateRange, fn(&T) → Date)`)——离开属于该期间的线路.
- `selection`(`(u64, &BTreeSet<u64>)`)——通过项目Press来传递所选行的ID.
- `height`(`f32`)——表可滚动部分的高度.

### 列和分类

`Column::new` 连接标题，宽带和函数，构建一个单元格的`&T` 通过`sortable` 发布比较器，并保存新的值`Sort` 在`Scene::update` 。

### 时间和线路选择

过滤器将设置为启用日期范围更新`DateRange`后检查字段，转移到`period`从行中获取日期功能，然后在过滤器旁边输出`matching_rows` 保存所选择的 ID 与显示顺序分开。

### 查看例子

设置日期范围, 排序一列并选择一行。 更改排序顺序, 并检查是否保留所选的同一记录 。

[Rust API](/api/rust/ffcrate_table/struct.Table.html)
