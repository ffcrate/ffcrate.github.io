# טבלאות

הגדירו עמודות עם טיפוסי Rust, מיינו רשומות, בחרו שורות וסננו לפי טווח תאריכים שכולל את שני הקצוות.

macOS: Windows

הגדירו בעזרת `Column<T>` רוחב ודרך ציור לתא. הוסיפו פונקציית השוואה כדי למיין את העמודה. `DateRange` כולל את שני תאריכי הקצה.

שמרו במודל את סדר המיון ואת מזהי הרשומות שנבחרו. הטבלה משאירה את הכותרת גלויה ומחברת טווח של שורות.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-gallery
```

הגדר טווח תאריך ומיין עמודה בטבלה פעילות. ספירת השורות עוקבת אחר המסנן.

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

## שימוש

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

### שולחנות וטבלה

- [`Column`](/api/rust/ffcrate_table/struct.Column.html) מתאר את התא, רוחבו, ואם יש צורך, את הנספח.
- [`Table::period`](/api/rust/ffcrate_table/struct.Table.html#method.period) כולל קווים מחוץ ללוח השנה.
- [`Table::selection`](/api/rust/ffcrate_table/struct.Table.html#method.selection) - מחבר את הבחירה במערך התעודה השמור.
- [`Sort::toggle`](/api/rust/ffcrate_table/struct.Sort.html#method.toggle) מעביר את הכיוון של העמודה שנבחרה.

### ערכים לוח שנה

- [`Date`](/api/rust/ffcrate_table/struct.Date.html) תאריך לוח שנה עם בדיקת תאימות.
- [`DateRange::parse`](/api/rust/ffcrate_table/struct.DateRange.html#method.parse) - קורא שני גבולות בפורמט של GYG-MM-DD.
- [`RangeError`](/api/rust/ffcrate_table/enum.RangeError.html) - טעויות של parsing and order of Limit.

## הגבלות

- בעת הקלדת, בחר אם אתה צריך לשמור את הבחירה של שורות מוסתרים.
