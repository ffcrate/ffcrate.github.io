# Dialog

Mantén el foco de teclado dentro del diálogo modal y devuélvelo al control que lo abrió al cerrarlo.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/dialog/) · [Ejemplo incorporado](/playground/embed/components/dialog/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, shown: bool, confirm: u64) -> Node {
    if shown {
        view! {
            <Dialog id={GlobalId::new(cx.action("finish"))} title="Complete the task?">
                <Button key={confirm} action={confirm} label="Complete."/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    }
}
```

## Ejemplo

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

## Métodos

- `new` ( `GlobalId Title and content` ) — Centers the modal bar y utiliza el título como nombre.
- `on_dismiss` ( `u64` ) — Efecto de la solicitud de cierre.
- `dismiss_on_outside` ( `bool` ) — Le permite cerrar el diálogo haciendo clic en el fondo.

### Confirmado o corto

Dale al diálogo un título específico y dos comandos comprensibles. Abre de `Scene::update`. El almacenamiento, la cancelación y el cierre cambian el mismo valor del estado en el modelo.

### El foco y el fondo

El diálogo abierto mantiene el foco de teclado dentro de la capa de módulo. Después de cerrar, el foco vuelve al elemento que lo ha abierto. Procesar `on_dismiss`, para cerrar Escape.

[Rust API](/api/rust/ffcrate/struct.Dialog.html)
