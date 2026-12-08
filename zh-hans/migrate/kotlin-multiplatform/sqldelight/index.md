# SQLDelight — FFCrate (英语).

· 部分报道

6,908 GitHub星等为2026-12-04. [指标来源](https://github.com/sqldelight/sqldelight).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `.sq, SqlDriver, generated queries` | `Migration, db::query, Connection::fetch` |
| `asFlow, mapToList, transaction` | Connection::transaction 和 Store 信号 |

## 移植步骤

将 .sq 和 .sqm 移动到可验证的迁移和查询列表中。在连接顶端将生成的接口替换为 Rust 适配器 。

### SQL 文件、驱动程序及类型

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

**检查修改**

读取相同行的迁移数据库.

### 从 SQL 和交易中流出

看看委员会审查后的情况 一次打个清理电话,转录你的寿命周期订阅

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

**检查修改**

制作承诺和回滚,在UI更新中区分它们.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

在一份现有副本上运行DDL,在犯罪后检查FREIGN关键文件、回滚和消费者通知。

## FFCrate 支持的功能

从SQL生成代码和观察到的查询驱动程序分别执行.

[FFCrate 文档](/zh-hans/api/#ffcrate-db) · [主要来源](https://cashapp.github.io/sqldelight/)
