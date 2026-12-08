# Hibernate ORM → FFCrate

Biblioteca · Necesita un adaptador

6,493 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/hibernate/hibernate-orm)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `@Entity, Session, mappedBy` | Esquema SQL, DTO y relaciones explícitas |
| `Lazy proxy, dirty checking, flush` | Descarga de imagen explícita y transacción |

## Porta la función

Deje el almacenamiento del servidor detrás de la antigua API. Para el cliente, seleccione DTO y sólo las tablas locales necesarias, reescribir consultas con enlaces obvios y transacciones.

### Entidades, cascadas y relaciones

Mover el ID, la cascada y el huérfanoRemoval reglas separadamente de SQL. No utilice una base de datos industrial para las importaciones de ensayos.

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

Comprobar para eliminar el registro y la integridad límite dependientes.

### Carga perezosa y unidad de trabajo

Diseñar la muestra deseada para la pantalla con antelación. Aplicar la grabación de forma explícita e ignorar las descargas obsoletas después de cambiar el filtro.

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

**Verifica los cambios**

Abra la vista con la relación y compruebe el número de solicitudes y relevancia.

## Comprueba el resultado

Compare el bloqueo optimista, la carga perezosa, las cascadas y la sincronización del cliente durante el conflicto.

## Qué admite FFCrate

FFCrate no tiene cartografías de Hibernate, anotaciones de ORM o sesión de persistencia.

[Documentación de FFCrate](/es/api/#ffcrate-db) · [Fuente primaria](https://hibernate.org/orm/documentation/)
