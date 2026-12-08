# Drift → FFCrate

Biblioteca · Cobertura parcial

3,306 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/simolus3/drift)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Table, schemaVersion, MigrationStrategy` | `Migration, db::query::Table, Column` |
| `watch(), transaction()` | Conexión: Transacción y tienda de instantáneas |

## Porta la función

Carry over the DDL and migrations. Compose reads from ffcrate-db columns and expressions, then update subscriber snapshots after commit.

### Cuadros, tipos y migraciones

Keep the migration order. Convert conditions to typed expressions and verify nullable and binary fields in results.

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

Actualizar la vieja base de datos y comparar el conteo de filas, tipos y limitaciones.

### Ver consulta y transacciones

Calcula tu imagen de la UI después de un compromiso exitoso. Suscríbete a una base de datos o una revisión de muestra en lugar de revisar cada marco.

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

Comprueba que la devolución de la transacción no hizo avanzar el contador de auditoría.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compruebe la actualización de dos esquemas anteriores, lecturas competitivas, y conseguir una nueva instantánea después de la vuelta.

## Qué admite FFCrate

El gráfico de consulta reactiva automática y la base de datos del navegador Drift no están incluidos en ffcrate-db .

[Documentación de FFCrate](/es/api/#ffcrate-db) · [Fuente primaria](https://drift.simonbinder.eu/)
