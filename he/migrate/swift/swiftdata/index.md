# מידע על FFCrate

SDK - כיסוי חלקי

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `@Model, Schema, ModelContainer` | ffcrate-db ו-SQL Migrations |
| `@Query, ModelContext.save` | פרסום ועדכונים על StoreSignal |

## הסבת התכונה

גרף מודל העברה, מערכות יחסים, schema ו @Query ל- DTO ולתאים. לאסוף יצוא נייטרלי מהגרסה הישנה יותר, לייבא ל- ffcrate-db באופן עצמאי.

### מודלים, סכימה ושאילתה

שמור את הזהות שלך ואת מערכות היחסים שלך.יצוא מהמכל המקורי עד התוכנית החדשה משתנה.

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

השווה את המספרים, מערכות היחסים, ואת התאריכים של שימור ישן וחדש.

### המונחים: Observation and Record change

לעדכן את התמונה לאחר ביצוע, ולהציג את עדכוני ההקשר של UI כמדינה מפורשת.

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

קורא לעימות שיא ולבדוק את העקביות של הרשימה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את רולבק, מפתחות זרים, לערוך טופס ולפתוח את המודל עם הנתונים הקודמים.

## במה FFCrate תומך

ORM, @Query ו-CloudKit מסנכרן צריך להינצל או להתפתח בנפרד.

[תיעוד FFCrate](/he/api/#ffcrate-db) · [מקור ראשוני](https://developer.apple.com/documentation/swiftdata)
