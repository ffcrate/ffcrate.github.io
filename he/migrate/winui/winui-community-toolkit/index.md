# Windows Community Toolkit FFCrate

ארכיון תגיות: Partial Cover

1,099 כוכבי GitHub ב-2026-12-04. [מקור אינדיקטור](https://github.com/CommunityToolkit/Windows)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `AdaptiveGridView, WrapPanel, StaggeredPanel` | View, רשת, עטיפה ותצוגה |
| `Behaviors, DataGrid, SettingsCard` | `Node, Action, ffcrate-table` |

## הסבת התכונה

לזהות את הפריסה, התנהגויות, ותכונות פלטפורמה שאתה משתמש, להתאים אותם עם Node, פעולות מכווצות, ו- WindowCommand, תוך שמירה על יישום Native מחייב.

### התאמת GridView, WrapPanel ופריסת

הזיזו את רוחב הכרטיס המינימלי ואת כללי העברה. בדוק את הפריסה המורכבת עם גבהים שונים של אלמנטים.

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

**בדיקת השינויים**

כאשר החלון צר, הקלפים נעים לקו הבא.

[תיעוד הדוגמה](/he/libraries/layout/)

### התנהגויות ושליטה מתקדמת

פעולות התנהגות להירשם באופן מפורש בתרשים בטבלה.Separate Table ובחירת הנושא ו- Windows chrome.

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

השוואת מיון וביצוע פקודות מהמקלדת.

[תיעוד הדוגמה](/he/libraries/table/)

## בדקו את התוצאה

בדוק Narrator, גדלים ב DPI שונים ולקבל פקודות מערכת בחלונות מרובים.

## במה FFCrate תומך

בדוק כל פלטפורמה שאתה משתמש כחלק המארח Windows שלך.

[תיעוד FFCrate](/he/libraries/desktop/) · [מקור ראשוני](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/)
