# Tables

Define columns with Rust types, sort the records, select rows and filter by an inclusive date range.

Platforms — macOS · Windows · Web.

Set a width and cell renderer on `Column<T>`. Add a comparator to make that column sortable. `DateRange` includes both endpoints.

Keep the sort order and selected record IDs in the model. The table keeps its header in view while mounting a range of rows.

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Set a date range and sort a column in Activity table. The row count follows the filter.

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

## Usage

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

### Table and Table

- [`Column`](/api/rust/ffcrate_table/struct.Column.html) Describes the cell, width and, if necessary, the comparator.
- [`Table::period`](/api/rust/ffcrate_table/struct.Table.html#method.period) Excludes lines outside of the calendar.
- [`Table::selection`](/api/rust/ffcrate_table/struct.Table.html#method.selection) - Connects the choice on the saved set of ID.
- [`Sort::toggle`](/api/rust/ffcrate_table/struct.Sort.html#method.toggle) Switches the direction of the selected column.

### Calendar values

- [`Date`](/api/rust/ffcrate_table/struct.Date.html) Calendar date with admissibility check.
- [`DateRange::parse`](/api/rust/ffcrate_table/struct.DateRange.html#method.parse) - Reads two borders in the format of GYGG-MM-DD.
- [`RangeError`](/api/rust/ffcrate_table/enum.RangeError.html) - Mistakes of parsing and order of borders.

## Limitations

- The sorting and selected ID is stored by the application. When filtering, select whether you need to save the selection of hidden lines.
