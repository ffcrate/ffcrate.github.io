# SQLDelight → FFCrate

Biblioteca · Cobertura parcial

6,908 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/sqldelight/sqldelight)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `.sq, SqlDriver, generated queries` | `Migration, db::query, Connection::fetch` |
| `asFlow, mapToList, transaction` | Connection::transaction y StoreSignal |

## Porta la función

Mover .sq y .m2 a una lista verificable de migraciones y consultas. Reemplazar la interfaz generada con adaptadores Rust tipo en la parte superior de la conexión.

### archivos SQL, controlador y tipos

Keep the schema versions. Move predicates and projections from the SQL files into composable Rust queries.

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

Lea la base de datos de migración con las mismas líneas.

### Flujo de SQL y Transacciones

Mira la revisión de los comités. Transferir su suscripción a ciclo de vida con una llamada de limpieza.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Verifica los cambios**

Hacer el compromiso y la devolución, distinguirlos en la actualización UI.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Ejecute el DDL en una copia existente, compruebe el FOREIGN KEY, rollback y notificación al consumidor después del compromiso.

## Qué admite FFCrate

La generación de código de SQL y el controlador de consulta observado se implementan por separado.

[Documentación de FFCrate](/es/api/#ffcrate-db) · [Fuente primaria](https://cashapp.github.io/sqldelight/)
