# SQLite — FFCrate (英语).

图书馆 · 可移动

11,240 GitHub → SQLite 镜像星等,位于2026-12-04. [指标来源](https://github.com/sqlite/sqlite) 星等为1,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `sqlite3_prepare, sqlite3_bind` | `db::query, Connection::fetch, Connection::apply` |
| `user_version, BEGIN, COMMIT, ROLLBACK` | 连接 : 移动和交易 |

## 移植步骤

请检查schema 和 user_version 兼容性。 使用设置和迁移的连接。 存储 WAL, 备份, 根据主机要求进行交易 。

### 请求和参数

Build typed queries from columns and predicates. Use Connection::query with Param for specialized SQLite statements.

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

与 NULL 的对比值,引号与数字.

### 基础版本和原子学

移动 DDL 版本和顺序, 从当前数据库中删除 schema 参考。 只有在 执行 后才能更新模型 。

**检查修改**

重复迁移中断和重复.

## 验证结果

运行副本迁移, 检查承诺, 回滚, 繁忙, 并在更新时保存文件 。

## FFCrate 支持的功能

SQLite旗和版本,扩展支持,浏览器选项取决于主机.

[FFCrate 文档](/zh-hans/api/#ffcrate-db) · [主要来源](https://www.sqlite.org/docs.html)
