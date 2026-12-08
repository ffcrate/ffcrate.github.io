# Table

הציגו רשומות בעמודות מטופסות עם מיון, בחירת שורות וסינון לפי תאריכים.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/table/) · [דוגמה:](/playground/embed/components/table/)

Libraries are ffcrate-table .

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

## דוגמה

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

## שיטות

- `new` ( `key, name, &[Column<T>], &[T], fn(&T) → u64`) - השתמש בנתונים ומזהה השייכים לזירה.
- `sort` (`Option<Sort>`) - עמודה פעילה וכיוון מיון.
- `period` (`(DateRange, fn(&T) → Date)`) - משאירה קווים נופלים בתוך התקופה.
- `selection` ( `(u64, &BTreeSet<u64>)`) - מצמיד את מזהה הקו שנבחר באמצעות ItemPress.
- `height` ( `f32`) - גובה החלק המגדרי של השולחן.

### עמודים וקטגוריות

`Column::new` מחבר את הכותרת, את מסלול רוחב ואת הפונקציה המבוססת על התא מתוך `&T` מדווח את השוואה דרך `sortable` ומחזיק ערך חדש `Sort` עד `Scene::update`.

### תקופת ההחלטה והבחירה של הקווים

מתעדכנים `DateRange` לאחר שבוחרים שדות, העברת לתפקוד קבלת תאריך `period` מהקו ויציאה `matching_rows` ליד המסנן.

### בדוק את הדוגמה

הגדר את טווח התאריך, סוג של עמודה ובחירת שורה.שנה את ההזמנה ובדוק כי אותו שיא נשאר נבחר.

[Rust API](/api/rust/ffcrate_table/struct.Table.html)
