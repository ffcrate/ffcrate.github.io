# Sqlite-net-pcl ⁇ FFCrate

المكتبة؛ التغطية الجزئية

4453 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/praeclarum/sqlite-net)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Table, PrimaryKey, SQLiteConnection` | `db::query::Table, Column, Connection::fetch` |
| `SQLiteAsyncConnection, RunInTransactionAsync` | مالكة خلفية لثنائي الفينيل متعدد البروم والمعاملات |

## انقل الوظيفة

اقرأ الرسم البياني في قاعدة بيانات المصدر وتسلط الضوء على الاستفسارات الصريحة والهجرة من أجل Rust.

### ألف - الخصائص والسجلات والطلبات

Declare columns using the existing schema. Compose reads from expressions and execute writes with Connection::apply.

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

Compare key and records in a copy of the database.

### الطلبات والمعاملات المتأخرة

ويقوم صاحب الرابطة بأداء عملية اتصال ثقيلة خارج وحدة التفتيش المشتركة، وينشر صورة بعد ارتكابها، ويُدرج التسجيل حسب الاقتضاء.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**التحقّق من التغييرات**

Simulate a recording error in two consecutive operations.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تشغيل تحديث لنسخة من قاعدة المستخدمين، مقارنة نتائج الاستفسارات والتحقق من التراجع.

## ما يدعمه FFCrate

يتم نقل الجيل الآلي من طلبات إدارة المخاطر المؤسسية والإخطارات المتعلقة بجمعها إلى طبقة مستودعكم.

[توثيق FFCrate](/ar/api/#ffcrate-db) · [المصدر الرئيسي](https://github.com/praeclarum/sqlite-net)
