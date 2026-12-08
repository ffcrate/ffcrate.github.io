# FFCrate

SDK - כיסוי חלקי

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `QSqlQuery, bindValue, QSqlRecord` | `db::query, Column, Connection::fetch` |
| `QSqlDatabase, transaction, rollback` | חיבור: עסקאות וצילום |

## הסבת התכונה

העברת פקודות SQLite ל- Rust פרמטרים ועסקאות, ולהשאיר את נהגי QSql לבסיס הרשת של השירות API.

### בקשות ובקשות

Convert local reads to typed expressions. Keep the remote QSqlDriver behind an API wherever the product requires it.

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

בדוק NULL ו-Uncode בעמודה.

### חיבורים ועסקאות

לזהות את הבעלים של החיבור ואת תוחלת החיים, ליישם את השינוי של המודל רק לאחר ביצוע.

**בדיקת השינויים**

מדגימים את השגיאה של הקלטת והפעלה מחדש של הדגימה.

## בדקו את התוצאה

השווה את אפס, מקומי / תאריך, מודל קריאה משותפת, שגיאות ירידה עסקאות.

## במה FFCrate תומך

ffcrate-db אינו מחליף את נהגי Qt SQL PostgreSQL/MySQL/ODBC.

[תיעוד FFCrate](/he/api/#ffcrate-db) · [מקור ראשוני](https://doc.qt.io/qt-6/qtsql-index.html)
