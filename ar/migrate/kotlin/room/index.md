# الغرفة ⁇ FFCrate

المكتبة؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `@Dao, @Query, RoomDatabase` | `db::query, Connection::fetch, Connection::transaction` |
| `Flow<T>, InvalidationTracker, Migration` | صور التخزين والهجرة |

## انقل الوظيفة

Keep the tables, indexes, foreign keys and migration versions. Rewrite DAO reads as typed ffcrate-db queries.

### إدارة الشؤون الإدارية، الطلبات والخطط

Move filters from the annotations into Rust expressions. Declare nullable columns and keep Room's transaction boundaries.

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

Compare the query fixture and the data after the version transition.

### Flow, Update and Versions

والاشتراك في البيانات مطلوب بعد الالتزام، وينبغي أن يكون للقراءة قبل الاشتراك طلقات احتياطية.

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

تحقق من تحديث وحدة التفتيش المشتركة بعد التسجيل والصمت بعد التراجع.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

Compare the results of the two schema versions, rollback and list update on the commit.

## ما يدعمه FFCrate

ولا تستورد الشروح التي تولدها إدارة الشؤون القانونية وجهاز تعقب التخلّص الآلي.

[توثيق FFCrate](/ar/api/#ffcrate-db) · [المصدر الرئيسي](https://developer.android.com/training/data-storage/room)
