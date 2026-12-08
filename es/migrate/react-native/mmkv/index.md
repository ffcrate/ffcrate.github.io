# React Native MMKV → FFCrate

Biblioteca · Cobertura parcial

8,534 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/margelo/react-native-mmkv)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `MMKV getAllKeys, getString, delete` | Exportación y Tienda Versioned |
| `useMMKVString, addOnValueChangedListener` | Tienda y use_sync_external_store |

## Porta la función

En la versión actual, descargue un conjunto de claves y valores de versión neutral. Ábrelo en la Tienda Temporal y publicarlo atómicamente después de comprobar, y transfiera los secretos a ffcrate-secrets.

### Formatos clave y migración

Exportar las claves a través de un MMKV de trabajo. Guardar los tipos, valores Unicode y versión, y volver a leer antes de publicar.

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

Probar repetir después de la interrupción y asegurarse de que los datos antiguos siguen siendo legibles.

### Lectura y escuchas simultáneas

Lea el disparo inicial y envíe notificaciones después de la grabación exitosa.Descargue los secretos por separado a través de un adaptador seguro.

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

Cambia el valor de otra pantalla y asegúrate de actualizar la imagen.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Revise los reimports después de la interrupción, los tipos, los valores Unicode, y no secretos de diagnóstico.

## Qué admite FFCrate

El almacenamiento FFCrate admite mmap en hosts nativos. El formato binario MMKV es incompatible.

[Documentación de FFCrate](/es/libraries/storage-options/) · [Fuente primaria](https://github.com/margelo/react-native-mmkv)
