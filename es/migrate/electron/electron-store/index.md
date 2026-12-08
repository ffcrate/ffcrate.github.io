# electron-store → FFCrate

Biblioteca · Cobertura parcial

5,032 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/sindresorhus/electron-store)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `schema, defaults, migrations` | Tienda y verificación |
| `onDidChange, watch, clear` | flasheshot |

## Porta la función

Describa el esquema/defaults y la ruta de datos del usuario. Copia la foto vieja, importa las entradas con la versión, y ponga los secretos en el almacenamiento del sistema.

### Archivo, esquema y defectos

Coincide con el diagrama actual y falta/default.Publicar la nueva versión sólo después de la lectura completa y la comprobación.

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

Descargar un archivo antiguo con campos vacíos y perdidos.

### Ajustes en varias ventanas

Publicar una única fuente de configuración para todas las instancias. Escriba la operación de reajuste como una acción separada.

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

Restablecer la configuración en una ventana y comprobar la otra.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compruebe las importaciones después de la entrada interrumpida, la migración incremental y la circulación de dos ventanas.

## Qué admite FFCrate

El formato de la tienda de electrones y el mecanismo onDidChange no son los mismos que la tienda FFCrate.

[Documentación de FFCrate](/es/libraries/storage-options/) · [Fuente primaria](https://github.com/sindresorhus/electron-store)
