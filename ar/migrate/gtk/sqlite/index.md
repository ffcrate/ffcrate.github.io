# SQLite ⁇ FFCrate

المكتبة؛ يمكن نقلها

11,240 GitHub · SQLite mirror stars at 2026-12-04. [مصدر المؤشر](https://github.com/sqlite/sqlite)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `sqlite3_prepare, sqlite3_bind` | `db::query, Connection::fetch, Connection::apply` |
| `user_version, BEGIN, COMMIT, ROLLBACK` | العلاقة: الهجرة والمعاملات |

## انقل الوظيفة

التحقق من التوافق بين الكيماويات والمستعملين - التحويل - استخدام الربط مع البيئات والهجرة - المقياس الحرفي المخزن، الدعم، والمعاملات وفقاً لمتطلبات المضيف.

### الطلبات والبارامترات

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

**التحقّق من التغييرات**

Contrast values with NUL, quotation marks and numbers.

### الصيغة الأساسية والذرية

نقل نسخ وأمر DDL، وإزالة الإشارة المرجعية من قاعدة البيانات الحالية، وتحديث النموذج فقط بعد ارتكابه.

**التحقّق من التغييرات**

Repeat the migration interruption and repeat.

## تحقّق من النتيجة

أجري عملية نقل نسخ، وتحقق من الإرتباط، وتراجع، وشغل، وإنقاذ الملفات عندما تستكمل.

## ما يدعمه FFCrate

وتعتمد أعلام ونسخ الموقع الشبكي، ودعم الإرشاد، وخيارات المصفوفين على الجهة المضيفة.

[توثيق FFCrate](/ar/api/#ffcrate-db) · [المصدر الرئيسي](https://www.sqlite.org/docs.html)
