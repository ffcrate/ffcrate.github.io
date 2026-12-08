# @ionic / almacenamiento → FFCrate

Biblioteca · Cobertura parcial

456 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/ionic-team/ionic-storage)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Ionic Storage create, drivers, keys` | Exportación y Tienda Versioned |
| `get, set, remove, ready` | snapshot y disponibilidad de StoreSignal |

## Porta la función

Guardar el espacio de nombres, el esquema clave y la exportación explícita de los datos de la aplicación existente. Separar la base de datos nativa, preferencias y secretos, y vincular el almacenamiento del navegador con el origen.

### Conductor, tipo de valor y migración

Identificar el controlador real que elijas. Guardar los tipos y reglas de la llave perdida hasta que se escribe a una nueva capa.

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

Exportar una entrada de SQLite y del controlador del navegador y comparar.

### Vigilancia y recuperación

Hacer el estado inicial de arranque y notificar a la UI después de que la grabación esté completa. Diluir el caché de tiempo de ejecución y el estado de larga duración.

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

Corre sin red y restaura el estado después de reiniciar.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compruebe las actualizaciones con datos de usuario, las importaciones de repetición y los diferentes controladores de plataforma.

## Qué admite FFCrate

El formato binario del viejo controlador depende de la plataforma. Compruebe la copia de los datos antes de cambiar.

[Documentación de FFCrate](/es/libraries/storage-options/) · [Fuente primaria](https://github.com/ionic-team/ionic-storage)
