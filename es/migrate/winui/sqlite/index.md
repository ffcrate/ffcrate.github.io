# SQLite → FFCrate

Biblioteca · Se puede mover

11,240 GitHub · estrellas de espejo SQLite a 2026-12-04. [Fuente del indicador](https://github.com/sqlite/sqlite)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `sqlite3_prepare, sqlite3_bind` | `db::query, Connection::fetch, Connection::apply` |
| `user_version, BEGIN, COMMIT, ROLLBACK` | Conexión: :migrado y transacción |

## Porta la función

Comprobar la compatibilidad con esquemas y user_version. Use Connection con configuraciones y migraciones. Almacene WAL, backup y transacciones según los requisitos de host.

### Solicitudes y parámetros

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

**Verifica los cambios**

Valores de contraste con NULL, comillas y números.

### Versión base y atomicidad

Mueva las versiones y el orden de DDL, retire la referencia de esquema de la base de datos actual. Actualice el modelo sólo después de comprometerse.

**Verifica los cambios**

Repita la interrupción de la migración y repita.

## Comprueba el resultado

Ejecute una migración de copia, compruebe el compromiso, vuelva a rodar, ocupado, y guarde archivos cuando se actualice.

## Qué admite FFCrate

Las banderas y versiones SQLite, soporte de extensión y opciones del navegador dependen del host.

[Documentación de FFCrate](/es/api/#ffcrate-db) · [Fuente primaria](https://www.sqlite.org/docs.html)
