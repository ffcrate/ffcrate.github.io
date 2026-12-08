# CommunityToolkit.Mvvm / Maui → FFCrate

Biblioteca · Necesita un adaptador

3,777 GitHub · CommunityToolkit.Mvvm stars at 2026-12-04. [Fuente del indicador](https://github.com/CommunityToolkit/dotnet)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `ObservableObject, RelayCommand` | reducción y habilitación de tipo |
| `WeakReferenceMessenger, ObservableValidator` | Imagen, alcance y limpieza explícita |

## Porta la función

Invent RelayCommand, ObservableProperty, Messenger, conducts y extensiones de plataforma. Mover comandos a Acción, propiedades a estado tipo, y suscripciones a ganchos limpios.

### Objeto observable y equipos

Exprese el dispositivo generado como Rust , CanExecute desde el modelo. Llame al comando ID de acción.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**Verifica los cambios**

Compruebe la acción antes y después del cambio.

### Mensajero, validación y DI

Diluir los eventos de autobús y la instantánea persistida. Ponga los errores del formulario al lado de los campos y reajuste al editar.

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

Cierre el destinatario del evento y repita la publicación.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Echa un vistazo a CanExecute, cancela el comando async, suscripciones de ciclo de vida y ahorra atención después de la transición.

## Qué admite FFCrate

Los generadores y el kit de herramientas de comportamiento XAML no funcionan dentro de Rust.

[Documentación de FFCrate](/es/libraries/hooks/) · [Fuente primaria](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/)
