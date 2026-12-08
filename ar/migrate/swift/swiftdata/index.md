# SwiftData ⁇ FFCrate

SDK − Partial coverage

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `@Model, Schema, ModelContainer` | ffcrate-db and SQL migrations |
| `@Query, ModelContext.save` | Transaction and notification of StoreSignal |

## انقل الوظيفة

:: رسم نموذجي للنقل، والعلاقات، والشيما المستنسخة، و &quot; كيري &quot; إلى DTO و &quot; المكيِّف &quot; ، وجمع تصدير محايد من النسخة القديمة، والاستيراد إلى ffcrate-db معاملة.

### النماذج والكيماويات والاستفسارات

حافظ على هويتك وعلاقاتك تصدير من الحاوية الأصلية حتى تغير الخطة الجديدة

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

Compare the numbers, relationships, and dates of old and new conservation.

### التغييرات الطارئة والمراقبة والسجلة

تحديث الصورة بعد ارتكابها، وعرض تحديثات السياق الخاص بالجامعة كدولة صريحة.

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

**التحقّق من التغييرات**

Call a record conflict and check the consistency of the list.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من التراجع، والمفاتيح الأجنبية، والتحرير، وفتح النموذج مع البيانات السابقة.

## ما يدعمه FFCrate

ORM, @Query and CloudKit coincide need to be save or developed separately.

[توثيق FFCrate](/ar/api/#ffcrate-db) · [المصدر الرئيسي](https://developer.apple.com/documentation/swiftdata)
