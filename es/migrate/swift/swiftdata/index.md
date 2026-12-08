# SwiftData → FFCrate

SDK · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `@Model, Schema, ModelContainer` | Migraciones ffcrate-db y SQL |
| `@Query, ModelContext.save` | Transacción y notificación de StoreSignal |

## Porta la función

Gráfico modelo de transferencia, relaciones, esquemas versionados y @Query a DTO y adaptador. Recoger exportación neutral de la versión anterior, importar a ffcrate-db transaccionalmente.

### Modelos, esquemas y consultas

Mantenga su ID y sus relaciones. Exporte desde el contenedor original hasta que el nuevo esquema cambie.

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

Compare los números, las relaciones y las fechas de conservación vieja y nueva.

### Contexto, observación y cambios registrados

Actualizar la imagen después de comprometerse, y mostrar actualizaciones de contexto UI como estado explícito.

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

Convoca un conflicto récord y comprueba la consistencia de la lista.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Revise la devolución, las teclas extranjeras, edite el formulario y abra el modelo con los datos anteriores.

## Qué admite FFCrate

ORM, @Query y la sincronización CloudKit deben ser salvados o desarrollados por separado.

[Documentación de FFCrate](/es/api/#ffcrate-db) · [Fuente primaria](https://developer.apple.com/documentation/swiftdata)
