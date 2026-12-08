# 核心数据 — FFCrate

SDK 部分覆盖率

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `NSManagedObject, NSManagedObjectID` | 域名和导出 |
| `NSFetchedResultsController, performBackgroundTask` | ffcrate-db、交易、快照 |

## 移植步骤

将 NSManaged ObjectContext 留在自己身上:在格式版本中卸下稳定的ID,字段和对象之间的链接,设计一个明确的Rust和迁移方案.

### 类型和对象ID

通过可读合同卸载关系和对象标识。分割临时和永久标识。

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**检查修改**

用相同的ID重复导入,不重复.

### 二. 背景、请求和移徙

写下交易的修改内容,并单独公布修改清单,检查连带删除规则和强制字段.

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

检查中转失败和回滚.

## 验证结果

打开数据库副本,检查合并冲突,后链接,孤对象和取消软件包导入.

## FFCrate 支持的功能

内部的SQLite Core Data文件不是公共模型格式.

[FFCrate 文档](/zh-hans/api/#ffcrate-db) · [主要来源](https://developer.apple.com/documentation/coredata)
