# 表格

用 Rust 类型定义列，支持排序、行选择和包含起止日期的范围筛选。

平台 — macOS → Windows → Web.

在 `Column<T>` 上设置列宽和单元格渲染函数。添加比较器后，该列可以排序。`DateRange` 包含起始和结束日期。

在模型中保留排序方式和选中记录的 ID。表格挂载一段行，并让表头保持可见。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate-gallery
```

设置日期范围,并在活动表格中排序一列。行数跟随过滤器。

## JSX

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

## 使用量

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
            <Button key={filter} action={filter} label={caption}/>
            <Table key={25} label="Projects" columns={&columns} rows={&rows} row_id={|row| row.0}
                   period={(range, |row| row.1)} height={140.0}/>
        </Column>
    }
}
```

## Rust API

### 桌子和表

- [`Column`](/api/rust/ffcrate_table/struct.Column.html) 描述单元格、宽度,并在必要时描述比较者。
- [`Table::period`](/api/rust/ffcrate_table/struct.Table.html#method.period) 不包括日历以外的行.
- [`Table::selection`](/api/rust/ffcrate_table/struct.Table.html#method.selection) - 连接保存的ID集上的选择.
- [`Sort::toggle`](/api/rust/ffcrate_table/struct.Sort.html#method.toggle) 切换选定列的方向.

### 日历值

- [`Date`](/api/rust/ffcrate_table/struct.Date.html) 日历日期与可接受性检查.
- [`DateRange::parse`](/api/rust/ffcrate_table/struct.DateRange.html#method.parse) - 以GYGG-MM-DD格式读取两个边框.
- [`RangeError`](/api/rust/ffcrate_table/enum.RangeError.html) - 边界解析和顺序错误.

## 限制

- 序列和所选择的 ID 存储在应用程序中. 在过滤时，请选择是否需要保存隐藏行的选项。
