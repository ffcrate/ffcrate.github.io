# Expo SQLite ⁇ FFCrate

المكتبة؛ التغطية الجزئية

:: 590 325 3 نانوغرام/لتر؛ تنزيلات مساحات من 2026-11-26 - 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-sqlite)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `openDatabaseAsync, getAllAsync` | `Migration, db::query, Connection::fetch` |
| `withTransactionAsync, change listener` | `Connection::transaction, StoreSignal` |

## انقل الوظيفة

Verify the file path and user_version. Move the schema into ffcrate-db migrations and compose reads from typed expressions.

### Schema and typed queries

Move the schema versions into migrations. Declare the column types and compose a query from its filter and projection.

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

Insert the title with quotation marks and read it in its entirety.

### المعاملات وردود الفعل على التسجيل

إخطار الرأي بعد الالتزام الناجح، لتحديد ترتيب الكتابة والتكرار.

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

قم بتبسيط الخطأ في المدخل الثاني، تحقق من التراجع.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تشغيل تحديث إلى نسخ من القاعدة مع WAL، التراجع، بارامترات محددة والبدء الباردة.

## ما يدعمه FFCrate

(بروزر سكيل) لا يعادل مكيفي الموقع الأصلي، ويحل بشكل منفصل ثبات الشبكة.

[توثيق FFCrate](/ar/api/#ffcrate-db) · [المصدر الرئيسي](https://docs.expo.dev/versions/latest/sdk/sqlite/)
