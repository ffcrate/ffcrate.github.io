# Datos básicos → FFCrate

SDK · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `NSManagedObject, NSManagedObjectID` | Identificación y exportación de dominio |
| `NSFetchedResultsController, performBackgroundTask` | ffcrate-db , transacción, instantánea |

## Porta la función

Deje NSManaged ObjectContext en su turno: descargue IDs estables, campos y enlaces entre objetos en versiones de formato, diseñe un Rust explícito y esquema de migración.

### Tipos y ID de objeto

Descargar las relaciones y los IDs de objetos mediante un contrato legible. Divide IDs temporales y permanentes.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Verifica los cambios**

Repita la importación con el mismo ID sin duplicados.

### Contexto, peticiones y migraciones

Escribe los cambios en la transacción y publica una revisión separada de la lista, revisa las reglas para la eliminación de cascada y los campos obligatorios.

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

Comprobar el fallo de la transacción media y el revolvimiento.

## Comprueba el resultado

Abra una copia de la base de datos, compruebe si se fusionan los conflictos, los backlinks, los objetos huérfanos y la cancelación de importaciones de paquetes.

## Qué admite FFCrate

El archivo SQLite Core Data interno no es un formato de modelo público.

[Documentación de FFCrate](/es/api/#ffcrate-db) · [Fuente primaria](https://developer.apple.com/documentation/coredata)
