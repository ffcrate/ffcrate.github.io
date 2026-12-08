# ראשי התיבות של FFCrate

ארכיון תגיות: Partial Cover

14,448 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/primefaces/primevue)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `InputText, Select, usePrimeVue` | `Field, Select, ColorRole` |
| `DataTable, Dialog, Menu` | `ffcrate-table, Dialog, ContextMenu` |

## הסבת התכונה

העברת נושא אסימונים, שדות, ועיכובים. DataTable שבור לתוך קבוצה של עמודות, מטפלים מסנן ומודל בחירה עם תעודות זהות יציבות.

### שדות, אפשרויות בחירה ונושא

ערך העברה, אפשרויות תוויות וערך ריק.תבנית האלמנט היא הפונקציה שלך, המדינה הנכים ומדינת המיקוד הם הנכסים שלך.

`select.rs`

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, hooks::Scope, view};

fn select(cx: &mut Scope<'_>) -> Node {
    let key = cx.action("lines");
    let options = [
        SelectOption::new(1, "Design"),
        SelectOption::new(2, "Research"),
        SelectOption::new(3, "Writing"),
    ];
    let picker = Select::new(key, cx.action("choose"), "Category", &options).searchable(true);
    // The picker routes every event kind to the same action ID.
    for kind in [
        ActionKind::Press,
        ActionKind::Change,
        ActionKind::ItemPress,
        ActionKind::Key,
    ] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

**בדיקת השינויים**

בחר באפשרות מהמקלדת ובדוק את החשיפה של טקסט ארוך.

[תיעוד הדוגמה](/he/components/select/)

### שולחן ומכשולים

הזיזו את המודל הממיין, את המסנן ואת פעולות המיתרים, ולהגדיר את כללי השכבה בנפרד מהמידע.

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

**בדיקת השינויים**

ממיין את השולחן ולפתוח את התפריט של הכניסה שנבחרה.

[תיעוד הדוגמה](/he/libraries/table/)

## בדקו את התוצאה

בדוק את מקלדת פופאפ, מסנן רב ערך, בחירת קו לאחר מיון, ואת הפריסה הניידת.

## במה FFCrate תומך

עבור נתונים מורכבים, בנפרד לבדוק את עץ המחרוזת, דפי טעינה מן השרת, וקישור שדות צורה.

[תיעוד FFCrate](/he/libraries/controls/) · [מקור ראשוני](https://primevue.dev/)
