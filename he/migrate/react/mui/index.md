# חומר UI - FFCrate

ארכיון תגיות: Partial Cover

99,438 כוכבי GitHub ב-2026-12-04. [מקור אינדיקטור](https://github.com/mui/material-ui)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Button, TextField, CircularProgress` | `Button, Field, Progress` |
| `createTheme, sx, palette` | נושא: ColorRole, Class |
| `MUI Dialog, Popover, Menu` | `Dialog, Popover, ContextMenu` |
| `MUI X DataGrid, getRowId, sortModel` | ffcrate-table, קו מזהה, מסנן |

## הסבת התכונה

העברת נושא אסימונים ל-Smantic ColorRole ולשיעורים. Match Button/TextField/Select/Select/Select/Dialog ולהדגיש את ה-DataGrid, DatePicker או ComboBox לחוזה נפרד.

### בוטטון, טקסט ומדדים

השוואת גודל, גירסה, תווית, מוגבלות וטעייה כללים כדי להיכנס, לשמור טיוטה / ערך ולבדוק בעת שליחת.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**בדיקת השינויים**

Check Read Only, Needd, Error and Affordable Focus.

### אפשרויות ואפשרויות

להעביר אסימונים ו overriding סדרי עדיפויות. sx עם CSS בוחרים להביע אפשרויות רכיב.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**בדיקת השינויים**

Switch שני הנושאים, לבדוק עם מוגבלויות וניגודיות גבוהה.

[תיעוד הדוגמה](/he/libraries/theme/)

### תגית: Popover and Focus

לציין את המעבר הסיבתי של סגירה והתמקדות חוזרת. לאשר את סדר השכבות בתפריט הנן.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**בדיקת השינויים**

פתח את הדו-שיח עם המקלדת, לסגור את הבריחה ולהחזיר את המיקוד.

[תיעוד הדוגמה](/he/components/dialog/)

### נתונים גריידיים ו- Line Selection

הזיזו את הדיאגרמת הדובר, את מודל המסנן ואת המסנן למדינה.בדקו את תאי העריכה ואת וירטואליזציה על נפח אמיתי.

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

החל את התקופה והסוג, ולאחר מכן לערוך את השורה שנבחרה.

[תיעוד הדוגמה](/he/libraries/table/)

## בדקו את התוצאה

בדוק את המדינות הנכות, המיקוד, דרישות / טרור, צפיפות ופורמטים מקומיים בשני הנושאים.

## במה FFCrate תומך

Components זמינים למטרה, גרסאות, MUI X החבילה, וירטואליזציה ואינטראקציות מזוננות נבדקות בנפרד.

[תיעוד FFCrate](/he/libraries/controls/) · [מקור ראשוני](https://mui.com/material-ui/getting-started/)
