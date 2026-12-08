# JDBC ⁇ FFCrate

APIs and Standards Need a Adapter

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `PreparedStatement, ResultSet` | `db::query, Column, Connection::fetch` |
| `DataSource, setAutoCommit, commit` | Connection::transaction or Save server |

## انقل الوظيفة

(ج) خادم مستقل (JDBC) و(المقر المحلي (SQLite) أترك سائق الخادم خلف الـ (API)، البيانات والمعاملات المحلية المعدة تنتقل إلى (ffcrate-db).

### البيانات المعدّة والوثيقة الختامية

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

**التحقّق من التغييرات**

تحقق من الوصلات الفارغة، NULL و البارمتر الخيط مع علامات اقتباس.

### الالتزام الآلي والمعاملات والتجميع

SQLite مناسبة لملف محلي أبقوا قواعد بيانات جي دي بي سي بعيدة خلف ميناء الخادم ووفروا سائل الصفقات

**التحقّق من التغييرات**

يقيس الفشل بعد التسجيل الأول ويتحقق من التراجع.

## تحقّق من النتيجة

تحقق من العزلة، والتراجع، ورسم خرائط لاغية، ووضع أخطاء، لا تُخرج الـ دي إس إن بكلمة سر

## ما يدعمه FFCrate

ffcrate-db is SQLite, not a universal implementation of JDBC.

[توثيق FFCrate](/ar/api/#ffcrate-db) · [المصدر الرئيسي](https://docs.oracle.com/javase/tutorial/jdbc/)
