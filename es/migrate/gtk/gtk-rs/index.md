# gtk-rs → FFCrate

Biblioteca · Necesita un adaptador

2,360 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/gtk-rs/gtk4-rs)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `gtk4::Widget, gio::ListModel, composite template` | Nodo, vista y escenario |
| `glib::clone!, connect_*, MainContext` | use_effect , StoreSignal y host |

## Porta la función

Guardar el modelo de datos Rust y resaltar la unión GTK. Transferir una pantalla con diseño, gestos y suscripciones a Escena, y transmitir las acciones del sistema GTK a través de la interfaz.

### Objetos GTK y Rust -views

El núcleo del dominio se puede reutilizar en Rust. Objetos gtk4 separados de las estructuras Rust y construir una nueva interfaz de usuario de datos.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Verifica los cambios**

Una sola fijación da las mismas teclas y texto de línea.

### Rc, glib::clone y suscripciones

No transfiera los punteros GTK al árbol. Utilice la instantánea y la señal en la frontera del host Rust, retire la conexión cuando esté cerrada.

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

Cambia el modelo original después de cerrar y comprobar por no llamar.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compruebe el orden de enfoque, Arrastre y suelte, cierre el diálogo y actualice los datos después de la devolución.

## Qué admite FFCrate

Para Linux nativo, utilice un host piloto existente. El navegador y los anfitriones nativos soportados se pueden montar desde una escena compartida.

[Documentación de FFCrate](/es/libraries/core/) · [Fuente primaria](https://gtk-rs.org/gtk4-rs/stable/latest/docs/gtk4/)
