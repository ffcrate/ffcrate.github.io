# SwiftData – FFCrate (英语).

SDK 部分覆盖率

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `@Model, Schema, ModelContainer` | ffcrate-db 和 SQL 迁移 |
| `@Query, ModelContext.save` | 交易和通知 StoreSignal |

## 移植步骤

将模型图,关系, 版本的schema 和 QQuery 传输到 DTO 和适配器 。 收集旧版本的中性导出, 以交易方式导入到 ffcrate-db 。

### 模型、计划和查询

保存您的身份和关系。 从原容器导出, 直到新方案改变为止 。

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

比较新旧保护的数量,关系和日期.

### 背景、观察和记录的变化

承诺后更新图像,并显示 UI 上下文更新为明确状态 。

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

调用记录冲突并检查列表的一致性.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

请检查date=中的日期值 (帮助) 回滚,外国密钥,编辑窗体,并用之前的数据打开模型.

## FFCrate 支持的功能

ORM,QQuery和CloudKit同步需要分别保存或开发.

[FFCrate 文档](/zh-hans/api/#ffcrate-db) · [主要来源](https://developer.apple.com/documentation/swiftdata)
