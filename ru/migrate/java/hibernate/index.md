# Hibernate ORM — FFCrate

Библиотека · Нужен адаптер

6 493 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/hibernate/hibernate-orm)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `@Entity, Session, mappedBy` | SQL schema, DTO и явные отношения |
| `Lazy proxy, dirty checking, flush` | явная загрузка снимка и транзакция |

## Как перенести

Оставьте серверное хранилище за прежним API. Для клиента выделите DTO и только нужные локальные таблицы, перепишите named queries с явными связями и транзакциями.

### Сущности, каскады и отношения

Перенесите правила ID, каскадов и orphanRemoval отдельно от SQL. Не используйте промышленную БД для пробного импорта.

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

**Что проверить**

Проверьте удаление зависимой записи и ограничение целостности.

### Lazy loading и unit of work

Спроектируйте нужную выборку для экрана заранее. Применяйте запись явно и игнорируйте устаревшие загрузки после изменения фильтра.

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

**Что проверить**

Откройте вид с отношениями и проверьте число запросов и актуальность.

## Проверка результата

Сверьте optimistic locking, lazy loading, каскады и синхронизацию клиента при conflict.

## Что поддерживается в FFCrate

В FFCrate нет Hibernate mappings, ORM annotations и persistence session.

[Документация FFCrate](/ru/api/#ffcrate-db) · [Первоисточник](https://hibernate.org/orm/documentation/)
