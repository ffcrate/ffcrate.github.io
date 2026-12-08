# SQLDelight ⁇ FFCrate

المكتبة؛ التغطية الجزئية

908 6 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/sqldelight/sqldelight)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `.sq, SqlDriver, generated queries` | `Migration, db::query, Connection::fetch` |
| `asFlow, mapToList, transaction` | Connection::transaction and StoreSignal |

## انقل الوظيفة

نقل (ف) و(سفم) إلى قائمة قابلة للتحقق من الهجرة والاستفسارات، يستعاض عن الواجهة المتولدة مع مكيفات Rust المطبعة على رأس العلاقة.

### SQL files, driver and types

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

**التحقّق من التغييرات**

Read the migratory database with the same lines.

### التدفقات من SQL and Transactions

انظر إلى استعراض ما بعد لجنة نقل اشتراكك في دورة الحياة بمكالمة واحدة للتنظيف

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

Make commit and rollback, distinguish them in the UI update.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تشغيل DDL على نسخة قائمة، والتحقق من فريق فورين كي، والانتكاس والإخطار الاستهلاكي بعد ارتكاب الجريمة.

## ما يدعمه FFCrate

ويجري تنفيذ عملية وضع مدونة من نظام SQL وسائق كويري الملاحظ على حدة.

[توثيق FFCrate](/ar/api/#ffcrate-db) · [المصدر الرئيسي](https://cashapp.github.io/sqldelight/)
