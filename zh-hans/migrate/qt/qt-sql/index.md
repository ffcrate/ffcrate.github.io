# Qt SQL → FFCrate 自动调试器

SDK 部分覆盖率

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `QSqlQuery, bindValue, QSqlRecord` | `db::query, Column, Connection::fetch` |
| `QSqlDatabase, transaction, rollback` | 连接: 交易和快照 |

## 移植步骤

将 SQLite 命令转移到 Rust 参数和交易,将 QSql 驱动程序留给 API 服务.

### 请求和约束力

Convert local reads to typed expressions. Keep the remote QSqlDriver behind an API wherever the product requires it.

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

在列中检查NULL和Unicode.

### 连接和交易

识别连接和寿命的拥有者。 仅在犯罪后应用模型的改变 。

**检查修改**

模拟录制错误并重新启动样本.

## 验证结果

比较无效, locale/ date, 共读模式, 以及交易掉落错误 。

## FFCrate 支持的功能

ffcrate-db不取代Qt SQL驱动程序 PostgreSQL/MySQL/ODBC.

[FFCrate 文档](/zh-hans/api/#ffcrate-db) · [主要来源](https://doc.qt.io/qt-6/qtsql-index.html)
