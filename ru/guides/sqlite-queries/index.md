# Составные запросы SQLite

Собирайте чтение и запись в SQLite из типизированных выражений Rust. Храните фильтры и запросы как значения и передавайте их базе данных при выполнении.

## Чтение из таблицы

Включите фичу `db` в `ffcrate` для доступа к `ffcrate::db`. При подключении отдельного пакета импортируйте `ffcrate_db` напрямую. Объявите таблицы и столбцы рядом с кодом, который обслуживает схему. Создавайте и обновляйте таблицы миграциями SQLite.

```rust
use ffcrate::db::{Connection, Error, Migration, query::{Column, Query, Table}};

const ORDERS: Table = Table::new("orders");
const ID: Column<i64> = ORDERS.column("id");
const TITLE: Column<String> = ORDERS.column("title");
const STATUS: Column<String> = ORDERS.column("status");
const TOTAL: Column<i64> = ORDERS.column("total_cents");

fn open_orders(minimum_cents: Option<i64>) -> Query<(i64, String)> {
    ORDERS.query()
        .filter(STATUS.eq("open"))
        .filter_if(minimum_cents.map(|cents| TOTAL.ge(cents)))
        .order_by(TOTAL.desc())
        .order_by(ID.asc())
        .limit(20)
        .select((ID, TITLE))
}

fn main() -> Result<(), Error> {
    let mut db = Connection::memory()?;
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL,
                                  status TEXT NOT NULL, total_cents INTEGER NOT NULL);",
    }])?;
    let order = ORDERS.insert([
        ID.set(1), TITLE.set("Labels"), STATUS.set("open"), TOTAL.set(1200),
    ]);
    let query = open_orders(Some(1000));
    let rows = db.transaction(|db| {
        db.apply(&order)?;
        db.fetch(&query)
    })?;
    assert_eq!(rows, vec![(1, String::from("Labels"))]);
    Ok(())
}
```

Каждый вызов `filter` добавляет условие через AND. Объединяйте условия с помощью `and`, `or` и `!` или возвращайте `Expr<bool>` из общей функции. Для одного значения используйте `select(TITLE)`, для кортежа — `select((ID, TITLE))`. Запрос без явной проекции возвращает строки со значениями SQLite типа `Value`.

## Как расширить запрос

| Задача | Использовать |
| --- | --- |
| Сравнить столбцы | `LEFT_ID.eq(RIGHT_ID)` для столбцов с одинаковым типом Rust |
| Проверить SQL NULL | `column.is_null()` или `column.is_not_null()` |
| Найти текст | `TITLE.contains("label")` ищет точную подстроку с учётом регистра, `TITLE.like("label%")` ищет по шаблону SQLite |
| Соединить таблицы или сгруппировать строки | `inner_join`, `left_join`, `group_by`, `having` и `count_all()` |
| Использовать вложенный запрос | `in_query` для выборки из одного столбца, `exists` для проверки наличия строк, `subquery` для именованного источника |
| Разбить результаты на страницы | Добавьте ключи сортировки через `order_by` и завершите их уникальным ключом. Укажите `limit` и `offset`. |

Укажите `Column<Option<T>>` для столбцов, допускающих NULL, и `column.nullable()` для обязательных столбцов, значение которых может отсутствовать справа в левом соединении. Отсутствующее значение декодируется в `None`. SQLite проверяет схему, а `fetch` возвращает ошибку, если результат нельзя прочитать в объявленный тип Rust.

Методы добавляют части в один SQL-оператор `SELECT`. Чтобы отфильтровать строки после применения лимита, используйте ограниченную выборку как источник нового запроса. Для обращения к вычисляемым столбцам во внешнем запросе задайте имена через `alias`.

```rust
let top = ORDERS.query()
    .order_by(TOTAL.desc())
    .order_by(ID.asc())
    .limit(10)
    .select((ID, TITLE, STATUS))
    .subquery("top_orders");
let title = top.column::<String>("title");
let status = top.column::<String>("status");
let id = top.column::<i64>("id");
let open_in_top_ten = top.query()
    .filter(status.eq("open"))
    .order_by(id.asc())
    .select(title);
let titles = db.fetch(&open_in_top_ten)?;
```

## Запись и просмотр SQL

Передавайте команды `Table::insert`, `Table::update` и `Table::delete` в `Connection::apply`. Для обновления и удаления укажите условие. Связанные чтения и записи выполняйте в `Connection::transaction`. Передавайте ошибки через `?`, чтобы откатить последовательность.

```rust
let id = 1;
let close_order = ORDERS.update(ID.eq(id), [STATUS.set("closed")]);
let read_status = ORDERS.query().filter(ID.eq(id)).select(STATUS);
let status = db.transaction(|db| {
    db.apply(&close_order)?;
    db.fetch(&read_status)
})?;
```

Вызовите `compile()`, чтобы увидеть SQL и параметры в порядке привязки. Библиотека экранирует имена и передаёт значения отдельно. Используйте `Migration` для DDL, а `Connection::query` или `Connection::execute` с `Param` для запросов, требующих собственного SQL.

Запросы выполняются синхронно на нативном соединении. Храните соединение в модуле данных или сервисе, который выполняет запросы. Для одинаковых наблюдаемых страниц в нативных приложениях и браузере используйте API коллекций записей.

[API запросов](/api/rust/ffcrate_db/query/) · [API записей](/api/rust/ffcrate_db/records/)
