# Habitación → FFCrate

Biblioteca · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `@Dao, @Query, RoomDatabase` | `db::query, Connection::fetch, Connection::transaction` |
| `Flow<T>, InvalidationTracker, Migration` | Imágenes de almacenamiento y migración |

## Porta la función

Keep the tables, indexes, foreign keys and migration versions. Rewrite DAO reads as typed ffcrate-db queries.

### DAO, Solicitudes y Plan

Move filters from the annotations into Rust expressions. Declare nullable columns and keep Room's transaction boundaries.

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

Compare la configuración de consulta y los datos después de la transición de la versión.

### Flujo, actualización y versiones

La suscripción a los datos se requiere después de la confirmación, y la lectura antes de la suscripción debe tener una instantánea de copia de seguridad.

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

Compruebe la actualización de la interfaz de usuario después de la grabación y el silencio después de la vuelta.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compare los resultados de las dos versiones de esquemas, rebobinado y actualización de lista en el commit.

## Qué admite FFCrate

Las anotaciones generadas por DAO y la Invalidación automáticaTracker no son importadas.

[Documentación de FFCrate](/es/api/#ffcrate-db) · [Fuente primaria](https://developer.android.com/training/data-storage/room)
