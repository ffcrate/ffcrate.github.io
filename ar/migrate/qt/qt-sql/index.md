# Qt SQL ⁇ FFCrate

SDK − Partial coverage

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `QSqlQuery, bindValue, QSqlRecord` | `db::query, Column, Connection::fetch` |
| `QSqlDatabase, transaction, rollback` | Connection: Transaction and snapshot |

## انقل الوظيفة

:: نقل أوامر موقع SQLite إلى بارامترات ومعاملات Rust، وترك السائقين QSql لقاعدة الشبكة إلى الخدمة API.

### الطلبات والملزمات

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

**التحقّق من التغييرات**

check NULL and Unicode in the column.

### الالتزامات والمعاملات

تحديد هوية صاحب العلاقة والفترة الزمنية، تطبيق تغيير النموذج فقط بعد ارتكابه.

**التحقّق من التغييرات**

يقيس خطأ التسجيل ويعيد تشغيل العينة.

## تحقّق من النتيجة

Compare null, locale/date, co-reading model, and transaction drop errors.

## ما يدعمه FFCrate

ffcrate-db لا يحلّ محل سائقي شركة Qt SQL (S PostgreSQL/MySQL/ODBC).

[توثيق FFCrate](/ar/api/#ffcrate-db) · [المصدر الرئيسي](https://doc.qt.io/qt-6/qtsql-index.html)
