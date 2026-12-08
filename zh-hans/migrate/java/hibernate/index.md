# 休眠ORM → FFCrate

库 需要适配器

2026-12-04. [指标来源](https://github.com/hibernate/hibernate-orm)时为6,493 GitHub恒星.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `@Entity, Session, mappedBy` | SQL 计划、 DTO 和明确的关系 |
| `Lazy proxy, dirty checking, flush` | 清晰图像下载和交易 |

## 移植步骤

将服务器保存在旧的 API 后面。 对于客户端, 请选择 DTO 和仅必要的本地表格, 重写带有明显链接和交易的命名查询 。

### 实体、级联和关系

将ID,级联,和孤儿Removal规则与SQL分开移动. 不要使用工业数据库进行试进口.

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

检查以删除依赖的记录并限制完整性.

### 懒惰的装载和工作单位

提前为屏幕设计想要的样本。 修改过滤器后, 明确应用录制并忽略过时的下载 。

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**检查修改**

用关系打开视图,检查请求数量和相关性.

## 验证结果

比较乐观的锁定,懒惰的加载,级联,以及冲突期间的客户端同步.

## FFCrate 支持的功能

FFCrate没有Hibernate映射,ORM说明,或持久性会话.

[FFCrate 文档](/zh-hans/api/#ffcrate-db) · [主要来源](https://hibernate.org/orm/documentation/)
