# Table

Show records in typed columns with sorting, row selection and a date range filter.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/table/) · [Built-in example](/playground/embed/components/table/)

Libraries used are ffcrate-table.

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

## Example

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

## Methods

- `new` (`key, name, &[Column<T>], &[T], fn(&T) → u64`) — Uses data and identifiers belonging to the scene.
- `sort` (`Option<Sort>`) — Active column and sorting direction.
- `period` (`(DateRange, fn(&T) → Date)`) — Leaves lines falling within the period.
- `selection` (`(u64, &BTreeSet<u64>)`) — Communicates the ID of the selected line via ItemPress.
- `height` (`f32`) — Height of the scrollable part of the table.

### Columns and sorting

`Column::new` connects the headline, the width track and the function that builds the cell from `&T`. Report the comparator through `sortable` and save a new value `Sort` to `Scene::update`.

### Period and selection of lines

Filter is set by the enabled date range. Updates `DateRange` after checking fields, transfer to `period` the date receipt function from the line and exit `matching_rows` next to the filter. Save the selected IDs separate from the order displayed.

### Check in the example.

Set the date range, sort a column and select a row. Change the sort order and check that the same record stays selected.

[Rust API](/api/rust/ffcrate_table/struct.Table.html)
