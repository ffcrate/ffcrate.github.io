# FFCrate

ארכיון תגיות: Partial Cover

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `@Dao, @Query, RoomDatabase` | `db::query, Connection::fetch, Connection::transaction` |
| `Flow<T>, InvalidationTracker, Migration` | אחסון תמונות וההגירה |

## הסבת התכונה

Keep the tables, indexes, foreign keys and migration versions. Rewrite DAO reads as typed ffcrate-db queries.

### DAO, בקשות ו- Scheme

Move filters from the annotations into Rust expressions. Declare nullable columns and keep Room's transaction boundaries.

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

השווה את תיקון השאילתה ואת הנתונים לאחר מעבר הגירסה.

### זרימה, עדכון וגרסאות

מנוי לנתונים נדרש לאחר ביצוע, וקריאה לפני המנוי צריכה להיות תמונה גיבוי.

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

בדוק את העדכון של UI לאחר הקלטה ושתיקה לאחר רולבק.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

השוו את התוצאות של שתי גרסאות של צ'מה, רולבק ועדכון הרשימה על המבצע.

## במה FFCrate תומך

אנטנות המיוצרות על ידי DAO ו- InvalidationTracker אינן מיובאות.

[תיעוד FFCrate](/he/api/#ffcrate-db) · [מקור ראשוני](https://developer.android.com/training/data-storage/room)
