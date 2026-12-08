# ג'אווה / JVM FFCrate

החליפו תצוגת Swing אחת תוך שמירה על המודל שלה והרצת עבודה ממושכת מחוץ לתהליכון האירועים.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Awt EventQueue, Swing JFrame, JavaFX Stage` | חלונות, תמונה, פקודות חלון |
| `ActionListener, ObservableValue` | `Action, Model, HookEvent` |
| `TableModel, TableView, RowSorter` | ffcrate-table, הקלטה יציבה |
| `JDBC, Hibernate, Bean Validation` | נמל שירות, ffcrate-db, סוגים של אימות |
| `SwingWorker, Task<V>, Executor` | עבודה, הודעות וביטול |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### Windows, לוחות ונהרות

לתרגם את החלון ואת לוחות מזוננו בנפרד.אל תעבירו את EDT או FX Application Messenger קורא מחשוב Rust.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**בדיקת השינויים**

פתח את החלון השני ובדוק את רצף הפעולות באמצעות מזהה החלון.

[תיעוד הדוגמה](/he/libraries/desktop/)

### שם הסרטון: JavaBeans and Properties

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```java
import javax.swing.*;

final class Counter extends JPanel {
    private int count;

    Counter() {
        setLayout(new BoxLayout(this, BoxLayout.Y_AXIS));
        var status = new JLabel("Count 0");
        var increment = new JButton("Add");
        var reset = new JButton("Reset");
        increment.addActionListener(event -> status.setText("Count " + ++count));
        reset.addActionListener(event -> {
            count = 0;
            status.setText("Count 0");
        });
        add(status);
        add(increment);
        add(reset);
    }
}
```

`two_button_counter.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter_with_reset(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count.saturating_add(1)));
    let reset = on_press(|e| count.set(e, 0));
    view! {
        <View>
            <Text text={format!("Count {}", count.get())}/>
            <Button action={add} label="Add"/>
            <Button action={reset} label="Reset"/>
        </View>
    }
}
```

**בדיקת השינויים**

Press Add twice, then Reset. The counter shows 2 and then 0.

### דגמי שולחן ובחירת

הזן סוגי עמודה וסוג כדי לסמן.אחסן את הבחירה על ידי מזהה הרשומה, כפי שמדד המיתרים משתנה כאשר מסונן.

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

ממיין ומסנן את השולחן, ולאחר מכן בצע פקודה על ההזמנה שנבחרה.

[תיעוד הדוגמה](/he/libraries/table/)

### JVM Code, SQL and Actation

שמור את שירות JVM עבור החוזה שבו הוא משרת יישומים אחרים.העברת בקשות העסקה המקומי להתאמה Rust הראשון.

`sql.rs`

```rust
#[cfg(feature = "db")]
use ffcrate::db::{
    Connection, Error, Migration,
    query::{Column, Table},
};

#[cfg(feature = "db")]
const ORDERS: Table = Table::new("orders");
#[cfg(feature = "db")]
const ID: Column<i64> = ORDERS.column("id");
#[cfg(feature = "db")]
const TITLE: Column<String> = ORDERS.column("title");

#[cfg(feature = "db")]
fn import_order(db: &mut Connection, id: i64, title: &str) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL);",
    }])?;
    let update = ORDERS.update(ID.eq(id), [TITLE.set(title)]);
    let insert = ORDERS.insert([ID.set(id), TITLE.set(title)]);
    db.transaction(|db| {
        if db.apply(&update)? == 0 {
            db.apply(&insert)?;
        }
        Ok(())
    })
}

#[cfg(feature = "db")]
fn lookup(db: &mut Connection, id: i64) -> Result<Option<String>, Error> {
    let order_title = ORDERS.query().filter(ID.eq(id)).select(TITLE);
    Ok(db.fetch(&order_title)?.into_iter().next())
}
```

**בדיקת השינויים**

לבדוק את כשל העסקה, לחזור על עצמה, ומחרוזת עם ציטוטים כפרמטר.

### פעילות לטווח ארוך

העברת הודעות למפתח המשימה.עדכון העץ בזרם UI באמצעות אירוע ההתקדמות.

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

להפעיל את המבצע ולוודא כי UI נשאר זמין, ולאחר מכן לבטל.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

23605 GitHub - OpenJDK כוכבים ב-2026-12-04. [מקור אינדיקטור](https://github.com/openjdk/jdk)

## השוואה ל־FFCrate

### אירועים ואירועים

#### `Java / JVM`

להרכיב את הלוחות עם מנהלי פריסה, פעולות ועדכונים קשורים למנהל אירוע AWT.

[תיעוד הפרויקט](https://docs.oracle.com/javase/tutorial/uiswing/concurrency/dispatch.html)

#### FFCrate

FFCrate מאפשר לך לדמות במפורש פעולות באמצעות Scene::update ולהרכיב פריסה מנקודות Rust משותפות.המסך ניתן לבדוק ב- Testkit מבלי להפעיל JVM.

[תיעוד FFCrate](/he/libraries/core/)

### חלונות וטייס אינטרנט

#### `Java / JVM`

קבוצות JavaFX משתנות לגרף סצנות ויוצרות חלונות שלב עצמאיים.

[תיעוד הפרויקט](https://openjfx.io/openjfx-docs/)

#### FFCrate

FFCrate משתמש בקלט יחיד, ניהול חלונות ומודל UI. ניתן לטייס את מסך השולחן ברשת עם שרת JVM הקודמת ופותח בנפרד.

[תיעוד FFCrate](/he/libraries/desktop/)

## תעדו את ההתנהגות המקורית

בנפרד שיעורי UI מ DAOs, משימות רקע וכללים עסקיים.Mark EDT / JavaFX Application Messenger, JNI, מודלים ספציפיים בטבלה ועסקאות DAO.

## הסבת התצוגה

השאירו את שירותי האביב או JVM מאחורי API הישן, להחליף לוחות ומאזינים עם סצנות / Node, TableModel עם מיתרים עם מזהים יציבים ו ffcrate-table.

## נתונים ומארח

להעביר JDBC, מיון וקבצים באמצעות חוזה מפורש.עבור Android, להשאיר את הצריכה עקבית לפעילות.עבור טייס Swing על לינוקס, השתמש במדריך דפדפן או להציל את מיכל Native הנוכחי.

## השוו בין שתי הגרסאות

בהשוואה לייצוא מיתרי, ייחודו, מחקה DAO ארוך, והשלמת יישום בסביבה שאינה תומכת.

[תיעוד הפרויקט](https://docs.oracle.com/javase/tutorial/uiswing/)

## ספריות וכלים

- [JUnit](/he/migrate/java/junit/index.md)
- [Hibernate ORM](/he/migrate/java/hibernate/index.md)
- [JavaFX/OpenJFX](/he/migrate/java/javafx/index.md)
- [ג'קסון](/he/migrate/java/jackson/index.md)
- [JDBC](/he/migrate/java/jdbc/index.md)
- [חדר חדר חדר](/he/migrate/java/room/index.md)
- [AWT](/he/migrate/java/swing/index.md)
- [WorkManager](/he/migrate/java/workmanager/index.md)
