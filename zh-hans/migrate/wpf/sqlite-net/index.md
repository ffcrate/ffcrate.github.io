# sqlite-net-pcl → FFCrate 互联网档案馆的存檔,存档日期2013-09-02.

· 部分报道

2026-12-04. [指标来源](https://github.com/praeclarum/sqlite-net)时为4,453颗GitHub星.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Table, PrimaryKey, SQLiteConnection` | `db::query::Table, Column, Connection::fetch` |
| `SQLiteAsyncConnection, RunInTransactionAsync` | DB 和交易的背景所有者 |

## 移植步骤

在源数据库中读取图表,并突出显示 Rust 的清晰查询和迁移。记录日期、可失效字段和密钥的序列化。

### 属性、记录和请求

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

**检查修改**

比较数据库副本中的密钥和记录.

### 同步请求和交易

连接的拥有者在UI外执行重的 I/O , 并在承诺后发布图片。 按需要将记录序列化 。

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

**检查修改**

在连续两次操作中模拟一个录制错误.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

运行更新到用户库副本,比较查询结果并检查回滚.

## FFCrate 支持的功能

自动生成 ORM 请求和收藏通知会转移到您的寄存层 。

[FFCrate 文档](/zh-hans/api/#ffcrate-db) · [主要来源](https://github.com/praeclarum/sqlite-net)
