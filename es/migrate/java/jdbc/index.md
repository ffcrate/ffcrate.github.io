# JDBC → FFCrate

APIs y estándares Necesita un adaptador

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `PreparedStatement, ResultSet` | `db::query, Column, Connection::fetch` |
| `DataSource, setAutoCommit, commit` | Connection::transaction o servidor guardado |

## Porta la función

Servidor separado JDBC y SQLite local. Deje el controlador del servidor detrás de la API , las declaraciones locales preparadas y las transacciones se mueven a ffcrate-db .

### Declaraciones preparadas y ResultadoSet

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

**Verifica los cambios**

Echa un vistazo al parámetro Resultado vacío, NULL y cadena con comillas.

### Compromiso automático, transacciones y estanqueidad

SQLite es adecuado para un archivo local. Mantenga las bases de datos JDBC remotas detrás del puerto del servidor y guarde la semántica de transacción.

**Verifica los cambios**

Simular el fallo después de la primera grabación y comprobar el revolvimiento.

## Comprueba el resultado

Compruebe el aislamiento, la devolución, las cartografías nulas y el ajuste de errores. No descargue el DSN con una contraseña.

## Qué admite FFCrate

ffcrate-db es SQLite, no una implementación universal de JDBC.

[Documentación de FFCrate](/es/api/#ffcrate-db) · [Fuente primaria](https://docs.oracle.com/javase/tutorial/jdbc/)
