# Qt SQL → FFCrate

SDK · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `QSqlQuery, bindValue, QSqlRecord` | `db::query, Column, Connection::fetch` |
| `QSqlDatabase, transaction, rollback` | Conexión: Transacción y instantánea |

## Porta la función

Transfiera comandos SQLite a parámetros y transacciones Rust y deje los controladores QSql para la base de red al servicio API.

### Solicitudes y obligaciones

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

**Verifica los cambios**

Compruebe NULL y Unicode en la columna.

### Conexiones y transacciones

Identificar al propietario de la conexión y la vida útil. Aplicar el cambio de modelo sólo después de la confirmación.

**Verifica los cambios**

Simular el error de grabación y reiniciar la muestra.

## Comprueba el resultado

Compare errores null, locale/date, modelo de colecta y caída de transacciones.

## Qué admite FFCrate

ffcrate-db no reemplaza los controladores Qt SQL PostgreSQL/MySQL/ODBC.

[Documentación de FFCrate](/es/api/#ffcrate-db) · [Fuente primaria](https://doc.qt.io/qt-6/qtsql-index.html)
