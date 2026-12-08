# Drift ⁇ FFCrate

المكتبة؛ التغطية الجزئية

3306 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/simolus3/drift)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Table, schemaVersion, MigrationStrategy` | `Migration, db::query::Table, Column` |
| `watch(), transaction()` | Connection: Transaction and snapshot store |

## انقل الوظيفة

Carry over the DDL and migrations. Compose reads from ffcrate-db columns and expressions, then update subscriber snapshots after commit.

### الجداول والأنواع والهجرة

Keep the migration order. Convert conditions to typed expressions and verify nullable and binary fields in results.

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

Update the old database and comparison row count, types, and limitations.

### الاستفسارات والمعاملات

قم بحساب صورتك للوحدة بعد أن تم الالتزام بها بنجاح، راجع إلى قاعدة بيانات أو عينات بدلاً من إعادة النظر في كل إطار.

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

check that the rollback of the transaction did not advance the audit counter.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من برنامجين سابقين، قراءات تنافسية، والحصول على صورة جديدة بعد التراجع.

## ما يدعمه FFCrate

ولا تدرج قاعدة بيانات دريفت للاستفسار التلقائي وقاعدة بيانات بروزر في ffcrate-db.

[توثيق FFCrate](/ar/api/#ffcrate-db) · [المصدر الرئيسي](https://drift.simonbinder.eu/)
