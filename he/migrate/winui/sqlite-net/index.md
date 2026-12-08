# FFCrate

ארכיון תגיות: Partial Cover

4,453 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/praeclarum/sqlite-net)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Table, PrimaryKey, SQLiteConnection` | `db::query::Table, Column, Connection::fetch` |
| `SQLiteAsyncConnection, RunInTransactionAsync` | בעל רקע של DB ועסקאות |

## הסבת התכונה

קרא את הדיאגרמה במסד הנתונים המקור ולהדגיש שאילתות מפורשות וגיראות עבור Rust .רשם את הסידור של תאריכים, שדות ומפתחות ללא תשלום.

### מסמכים, רשומות ובקשות

Declare columns using the existing schema. Compose reads from expressions and execute writes with Connection::apply.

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

השוואת מפתחות ורשומות בהעתק של מסד הנתונים.

### בקשות ועסקאות מסונכרנות

הבעלים של החיבור מבצע I/O כבד מחוץ ל-UI, מפרסם תמונה לאחר ביצוע.Serialize את ההקלטה שבה הוא נדרש.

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

מדגימים טעות בהקלטה בשני פעולות רצופות.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

הפעל את העדכון עותק של בסיס המשתמש, להשוות את התוצאות של שאילתות ולבדוק את רולבק.

## במה FFCrate תומך

דור אוטומטי של בקשות ORM והודעות איסוף מועבר לשכבת ה-Repository שלך.

[תיעוד FFCrate](/he/api/#ffcrate-db) · [מקור ראשוני](https://github.com/praeclarum/sqlite-net)
