# JDBC FFCrate

API וסטנדרטים צריכים מתאם

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `PreparedStatement, ResultSet` | `db::query, Column, Connection::fetch` |
| `DataSource, setAutoCommit, commit` | Connection::transaction או שרת הציל |

## הסבת התכונה

שרת בנפרד JDBC ו-SQLite המקומי. Leave the Server מאחורי API , דוחות מקומיים מוכנים ועסקאות לעבור ffcrate-db .

### הצהרות מוכוננות ותוצאות

Describe local reads with typed columns and bound expressions. Verify NULL and numeric decoding.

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

לבדוק את התוצאות הריקות, NULL ופרמטר מיתר עם סימני מכסות.

### Auto-commit, עסקאות וגלישה

SQLite מתאים לקובץ מקומי. שמור את מסדי הנתונים JDBC המרוחקים מאחורי נמל השרת ושמור את הסימנטיקה של העסקה.

**בדיקת השינויים**

מדגימים את הכישלון לאחר ההקלטה הראשונה ובדקו את ה-Rrollback.

## בדקו את התוצאה

בדוק את בידוד, רולבק, מיפוי אפס והגדרת שגיאות.אל תפיק את DSN עם סיסמה.

## במה FFCrate תומך

ffcrate-db הוא SQLite, לא יישום אוניברסלי של JDBC.

[תיעוד FFCrate](/he/api/#ffcrate-db) · [מקור ראשוני](https://docs.oracle.com/javase/tutorial/jdbc/)
