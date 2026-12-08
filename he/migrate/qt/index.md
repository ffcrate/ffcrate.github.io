# Qt / QML - FFCrate

תעדו את המודל, המיון והבחירה של תצוגת Qt לפני בנייתה מחדש ב־JSX.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Item, property, signal, Connections` | צומת, מדינה ופעולה |
| `anchors, RowLayout, ColumnLayout` | תצוגה, גמיש, רשת ומגבלות |
| `QAbstractItemModel, dataChanged, QML delegate` | ffcrate-table, מחרוזת זיהוי, רשומות גלויות |
| `QThread, queued signal, Job` | Worklet, מארח ותאריך הודעות |
| `Qt Multimedia, QWindow, platform plugin` | חבילות מערכת, WindowSpec, Host Capabilities |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### עץ QML, Properties and Signals

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```qml
import QtQuick
import QtQuick.Layouts

RowLayout {
    required property string title
    required property bool urgent
    Text { text: parent.title }
    Text { visible: parent.urgent; text: "Urgent" }
}
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**בדיקת השינויים**

Toggle the flag and keep the enclosing row identity unchanged.

### Anchors, פריסות ומצגות

עמדות נפרדות מעוגנות מגנים חוצה-סטרצ', גדלים ובודדות, מאגדות עוגן מורכבות לקבוצות.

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

משנה את החלון ומאפשר דרוג.

[תיעוד הדוגמה](/he/libraries/layout/)

### שולחנות מודל ונציגים

תקנו את נתוני המיתרים, את תצוגת התא, ואת הודעת השינוי. שלח את מיון ומסנן לחלק המבחן.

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

עדכון אחד ללא אובדן המחרוזת הפעילה והפילטר.

[תיעוד הדוגמה](/he/libraries/table/)

### קישורים וחיבור תור

הקוד החישובי לוקח את הנתונים שבבעלותו. Note אשר אובייקטים נשארים על זרם GUI, וכאשר המפיק מסתיים.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**בדיקת השינויים**

מאשר את האפשרות לבטל ולסגור את החלון במהלך עיבוד.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### מודולים מערכתיים, חלונות ומערכת היעד OS

לעשות מטריצה של מערכות הפעלה מטרות ופעולות. ראשית, לבדוק המארחים האמיתיים עבור הגשה, מקלדת ומולטימדיה.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**בדיקת השינויים**

להפעיל סצנה אחת על כל מארח, כולל תכונות לא זמינות.

3,134 כוכבים GitHub - בסיס Qt ב 2026-12-04. [מקור אינדיקטור](https://github.com/qt/qtbase)

## השוואה ל־FFCrate

### המונחים: Layout and Model

#### `Qt / QML`

Qt Quick קישורים QML מחייבת ו- C++/QObject מודלים. Qt Widgets משתמשת בקרות ובמודלים שלה.

[תיעוד הפרויקט](https://doc.qt.io/qt-6/qtquick-index.html)

#### FFCrate

ב FFCrate , Rust nodes ופעולה מקשרים את הנוף למודל המסוגל ישירות, וניתן לפרסם את הסצנה על המארח הילידים ועל DOM הסימנטטית.

[תיעוד FFCrate](/he/libraries/core/)

### שולחן ודיווח

#### `Qt / QML`

Qt Model/View קישורים מודל, ייצוג ונציגי תאים.

[תיעוד הפרויקט](https://doc.qt.io/qt-6/model-view-programming.html)

#### FFCrate

שולחן FFCrate מקבל עמודות מטיפוס ומפתחי מיתר יציבים, והתקופה, המסנן והבחירה ניתן לאמת על ידי תרחישים בודדים בסצינה משותפת.

[תיעוד FFCrate](/he/libraries/table/)

## תעדו את ההתנהגות המקורית

ממציאי QObject Life, QAbstractItemModel, QML מחייב, Qt Quick Scene Graph ו- C++ מודולים. ציין היכן נדרש לינוקס/מחוספס.

## הסבת התצוגה

להחליף פריטים QML ו- QWidget עם View/Node. Signals/slots תואם פעולה ו- Snapshots, מדינות חזותיות לסגנונות ולעבורה. Leave a קיים עם משטח ייעודי במהלך שלב המעבר.

## נתונים ומארח

שמור תצורה של SQLite ו-schema. עבור ספריות C++, השתמש בגבולות צרים של ABI C שלך ביישום קבלת הודעות הקלדה.

## השוו בין שתי הגרסאות

בהשוואה למיין ולנציגים, למפתחים, למערכת IME, לקורא מסך ולפלטפורמת ריצה לפני מחיקת המארח הקודם.

[תיעוד הפרויקט](https://doc.qt.io/qt-6/qtqml-index.html)

## ספריות וכלים

- [GStreamer](/he/migrate/qt/gstreamer/index.md)
- [Qt Quick / QML](/he/migrate/qt/qt-quick/index.md)
- [Qt Multimedia](/he/migrate/qt/qt-multimedia/index.md)
- [Embedded Slint / גרפיקה מוטבעת](/he/migrate/qt/embedded/index.md)
- [Qt Graphs](/he/migrate/qt/qt-graphs/index.md)
- [דגם Qt Model/View](/he/migrate/qt/qt-model-view/index.md)
- [Qt SQL](/he/migrate/qt/qt-sql/index.md)
- [לינוקס שולחן העבודה](/he/migrate/qt/wayland/index.md)
