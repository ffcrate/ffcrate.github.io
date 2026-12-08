# JDBC – FFCrate 电源

APIs 和标准需要适应器

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `PreparedStatement, ResultSet` | `db::query, Column, Connection::fetch` |
| `DataSource, setAutoCommit, commit` | Connection::transaction 或已保存的服务器 |

## 移植步骤

单独的服务器 JDBC 和本地 SQLite 。 将服务器驱动程序留在 API 后面, 本地准备的语句和交易移动到 ffcrate-db 。

### 发言稿和结果集

Describe local reads with typed columns and bound expressions. Verify NULL and numeric decoding.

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

检查带有引号的空结果集, NULL 和字符串参数.

### 自动承诺、交易和集合

SQLite 适合本地文件。 将远程 JDBC 数据库保存在服务器端口后, 并保存交易语义 。

**检查修改**

在第一次录制后模拟失败,并检查回滚.

## 验证结果

检查隔离、 回滚、 无效映射和设置错误。 不要用密码输出 DSN 。

## FFCrate 支持的功能

ffcrate-db是SQLite,并非JDBC的普遍执行.

[FFCrate 文档](/zh-hans/api/#ffcrate-db) · [主要来源](https://docs.oracle.com/javase/tutorial/jdbc/)
