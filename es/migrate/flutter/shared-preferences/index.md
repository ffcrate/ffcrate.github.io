# compartido_preferencias → FFCrate

Biblioteca · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `getString, getBool, setInt` | Claves de tienda y versión |
| `reload, SharedPreferencesAsync` | suscriptores |

## Porta la función

Descargar claves y tipos en una versión de transición. Importar a una tienda de tipo y almacenar la versión de migración. Secretos y grandes datos toman de preferencias.

### Llaves y tipos

Escribe por defecto y tipo clave. La presencia de una clave y su falso/0 son estados diferentes cuando se leen datos antiguos.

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

Compruebe el nuevo perfil sin claves y actualizar con false/0.

### Consistencia de la imagen

Para múltiples propietarios, sincronizar la lectura después de la grabación. Dar a los observadores una oportunidad de la versión.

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

Actualizar el ajuste desde una ventana diferente y comprobar ambas escenas.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Revise la versión antigua del archivo, valores predeterminados, acceso paralelo y reimportación después de un accidente.

## Qué admite FFCrate

El formato general de las preferencias de la plataforma no es directamente compatible con la tienda.

[Documentación de FFCrate](/es/libraries/storage-options/) · [Fuente primaria](https://pub.dev/packages/shared_preferences)
