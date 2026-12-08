# Hibernate ORM FFCrate

المكتبة: تحتاج إلى مكيّف

6493 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/hibernate/hibernate-orm)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `@Entity, Session, mappedBy` | SQL schema, DTO and explicit relationships |
| `Lazy proxy, dirty checking, flush` | تحميل الصور التوضيحية والمعاملات |

## انقل الوظيفة

اتركوا مخزن الخادم خلف القديم API- بالنسبة للزبون، اختيار مكتب المدعي العام، والجداول المحلية الضرورية فقط، إعادة صياغة الاستفسارات المسماة بوصلات ومعاملات واضحة.

### الكيانات والسلاسل التعاقبية والعلاقات

حرّكوا الهويّة، والسلاسل التعاقبيّة، وقواعد إزالة الأيتام بمعزل عن (سي كي إل)، لا تستخدموا قاعدة بيانات صناعيّة لواردات التجارب.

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

تحقق لحذف السجل المعال والحد من النزاهة.

### التحميل الكسول ووحدة العمل

تصميم العينة المطلوبة للشاشة مقدماً، تطبيق التسجيل بشكل صريح وتجاهل التحميلات القديمة بعد تغيير المرشح.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**التحقّق من التغييرات**

فتح النظر في العلاقة والتحقق من عدد الطلبات وصلاحيتها.

## تحقّق من النتيجة

Compare optimistic locking, lazy loading, cascades, and client coincidehronization during conflict.

## ما يدعمه FFCrate

FFCrate ليس لديه خرائط هيبرنيت، وشروح إدارة المخاطر المؤسسية، أو دورة مستمرة.

[توثيق FFCrate](/ar/api/#ffcrate-db) · [المصدر الرئيسي](https://hibernate.org/orm/documentation/)
