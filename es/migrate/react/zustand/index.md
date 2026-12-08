# Zustand → FFCrate

Biblioteca · Se puede mover

59,165 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/pmndrs/zustand)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `create, vanilla store, subscribe` | `use_sync_external_store, StoreSignal` |
| `useStore(selector), shallow, persist` | use_memo y el estado versionado |

## Porta la función

Elevar una Rust -store con un estado tipo. Devuelve la imagen inmutable seleccionada a los suscriptores a través de use_sync_external_store, y persiste en un formato versionado.

### Creación de una tienda, set y suscripción

Suscribir y leer la imagen de forma limpia. El modelo de la tienda puede permanecer un tipo Rust independiente.

**Исходная интеграция**

```tsx
import { create } from "zustand";

const useRevision = create<{ value: number; refresh: () => void }>(
  set => ({ value: 0, refresh: () => set(state => ({ value: state.value + 1 })) }),
);
export function Revision() {
  const { value, refresh } = useRevision();
  return <button onClick={refresh}>Revision {value}</button>;
}
```

**API FFCrate для переноса**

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

Actualizar fuera del componente debe llegar al suscriptor sin volver a crear la pantalla.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Selectores y persistencia

Guardar los derivados por entrada. Persistir, mover la clave, versión y selección de campo antes de abrir una nueva aplicación.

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

Compruebe el disparo parcial y la versión incompatible de la bóveda.

## Comprueba el resultado

Cambia los dos campos independientes y asegúrate de que el segundo consumidor no se actualice al principio.

## Qué admite FFCrate

El esquema de serialización, middleware y fuente de tiempo se determinan por la aplicación.

[Documentación de FFCrate](/es/libraries/hooks/#api) · [Fuente primaria](https://zustand.docs.pmnd.rs/)
