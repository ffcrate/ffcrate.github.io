# FFCrate

ניתן להעביר ספרייה

11240 GitHub - כוכבי מראה של SQLite ב-2026-12-04. [מקור אינדיקטור](https://github.com/sqlite/sqlite)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `sqlite3_prepare, sqlite3_bind` | `db::query, Connection::fetch, Connection::apply` |
| `user_version, BEGIN, COMMIT, ROLLBACK` | קשר: הגירה ועסקה |

## הסבת התכונה

בדוק schema ו- User_version תאימות. השתמש בקשר עם הגדרות וגירדות.חנות WAL, גיבוי ועסקאות בהתאם לדרישות המארחות.

### בקשות ופרמטרים

Build typed queries from columns and predicates. Use Connection::query with Param for specialized SQLite statements.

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

Contrast ערכים עם NULL, סימני מכסה ומספרים.

### גרסת בסיס ואטומיות

הזיזו את הגרסאות והסדר של DDL, להסיר את ההתייחסות של סכימה ממסד הנתונים הנוכחי.עדכון המודל רק לאחר ביצוע.

**בדיקת השינויים**

חזור על ההפרעה הגירה וחזרה.

## בדקו את התוצאה

הפעל עותק הגירה, לבדוק לבצע, רולבק, עסוק, ולהציל קבצים בעת עדכון.

## במה FFCrate תומך

דגלים וגרסאות של SQLite, תמיכה בהרחבה, ואפשרויות הדפדפן תלויות במארח.

[תיעוד FFCrate](/he/api/#ffcrate-db) · [מקור ראשוני](https://www.sqlite.org/docs.html)
