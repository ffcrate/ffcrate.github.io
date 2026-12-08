# sqlite-net-pcl → FFCrate

Biblioteca · Cobertura parcial

4,453 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/praeclarum/sqlite-net)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Table, PrimaryKey, SQLiteConnection` | `db::query::Table, Column, Connection::fetch` |
| `SQLiteAsyncConnection, RunInTransactionAsync` | titular de antecedentes de DB y transacciones |

## Porta la función

Lea el diagrama en la base de datos fuente y resaltar consultas explícitas y migraciones para Rust . Recordar la serialización de fechas, campos nulos y claves.

### Atributos, registros y solicitudes

Declare columns using the existing schema. Compose reads from expressions and execute writes with Connection::apply.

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

Compare las teclas y los registros en una copia de la base de datos.

### Solicitudes y transacciones asincrónicas

El propietario de la conexión realiza un I/O pesado fuera de la interfaz de usuario, publica una imagen después de la confirmación. Serializa la grabación donde se requiere.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**Verifica los cambios**

Simular un error de grabación en dos operaciones consecutivas.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Ejecute la actualización a una copia de la base de usuario, compare los resultados de las consultas y compruebe el rollback.

## Qué admite FFCrate

La generación automática de solicitudes de ORM y notificaciones de recogida se transfiere a su capa de repositorio.

[Documentación de FFCrate](/es/api/#ffcrate-db) · [Fuente primaria](https://github.com/praeclarum/sqlite-net)
