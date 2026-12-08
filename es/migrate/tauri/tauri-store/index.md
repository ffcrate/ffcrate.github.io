# Tauri Store → FFCrate

Biblioteca · Cobertura parcial

337,515 npm · @tauri-apps/plugin-store descargas para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-store)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Store.deserialize, LazyStore, entries` | testable |
| `onKeyChange, set, save` | `StoreSignal, use_sync_external_store` |

## Porta la función

Exportar la antigua tienda JSON bajo la versión de esquema. Coincide valores y comportamiento perezoso/por defecto, importar a la ffcrate-storage con el marcador atómico.

### Almacenar datos y exportaciones neutrales

Guardar las llaves y sus tipos, contar la exportación en la copia individual, excluir los secretos del conjunto general.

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

Compruebe la versión desconocida y guardar Unicode.

### Suscripción y grabación de ajustes

Publicar la imagen después de aplicar los cambios en el almacenamiento. Describir la interfaz de usuario de la instancia cuando se cierra.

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

Cambiar el ajuste desde la segunda ventana.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Revise la primera ejecución libre de archivos, vuelva a correr cuando se interrumpa, y guarde la copia antigua.

## Qué admite FFCrate

Native Store FFCrate no lee automáticamente el plugin JSON.

[Documentación de FFCrate](/es/libraries/storage-options/) · [Fuente primaria](https://v2.tauri.app/plugin/store/)
