# SQLDelight - FFCrate

ארכיון תגיות: Partial Cover

6,908 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/sqldelight/sqldelight)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `.sq, SqlDriver, generated queries` | `Migration, db::query, Connection::fetch` |
| `asFlow, mapToList, transaction` | Connection::transaction ו- StoreSignal |

## הסבת התכונה

הזיזו .sq ו .sqm לרשימה ויזואלית של הגירה ושאילתות.החלפת ממשק שנוצר עם מתאם Rust מטיפוס על גבי חיבור.

### קבצי SQL, נהג וסוגים

Keep the schema versions. Move predicates and projections from the SQL files into composable Rust queries.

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

קורא את מסד הנתונים המגרטורי עם אותם קווים.

### זרם מ-SQL ועסקאות

בדוק את הסקירה שלאחר ה-committee. להעביר את המנוי למחזור החיים שלך עם שיחת ניקוי אחת.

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

לבצע ולגלגל, להבדיל אותם בעדכון UI.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

הפעל את DDL על עותק קיים, לבדוק את KEY, רולבק והודעת צרכנים לאחר ביצוע.

## במה FFCrate תומך

הדור של הקוד מ-SQL ונהג קווירי הנצפה ייושמו בנפרד.

[תיעוד FFCrate](/he/api/#ffcrate-db) · [מקור ראשוני](https://cashapp.github.io/sqldelight/)
