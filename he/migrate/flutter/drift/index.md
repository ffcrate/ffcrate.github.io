# FFCrate

ארכיון תגיות: Partial Cover

3,306 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/simolus3/drift)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Table, schemaVersion, MigrationStrategy` | `Migration, db::query::Table, Column` |
| `watch(), transaction()` | חיבור: עסקה וחנות צילום |

## הסבת התכונה

Carry over the DDL and migrations. Compose reads from ffcrate-db columns and expressions, then update subscriber snapshots after commit.

### שולחנות, סוגי הגירה

Keep the migration order. Convert conditions to typed expressions and verify nullable and binary fields in results.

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

עדכון מסד הנתונים הישן ולהשוות ספירת שורות, סוגים ומגבלות.

### צפה בשאילתה ועסקאות

חישוב תמונת UI שלך לאחר ביצוע מוצלח.מנוי מסד נתונים או סקירה מדגם במקום revisiting כל מסגרת.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**בדיקת השינויים**

בדוק כי ה-Relback של העסקה לא קידמ את הדלפק הביקורת.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק שדרוג משתי תוכניות קודמות, קריאה תחרותית, ולקבל תמונה חדשה לאחר רולבק.

## במה FFCrate תומך

גרף השאילתה האוטומטי ומסד הנתונים של הדפדפן Drift אינם נכללים ב- ffcrate-db.

[תיעוד FFCrate](/he/api/#ffcrate-db) · [מקור ראשוני](https://drift.simonbinder.eu/)
