# GestureDetector

Notifica a la escena las fases de un toque, arrastre, pellizco u otro gesto configurado.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/gesture-detector/) · [Ejemplo incorporado](/playground/embed/components/gesture-detector/)

## JSX

```rust
use ffcrate::{ActionKind, Gesture, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let offset = use_state(|| 0_f32);
    let drag = on(ActionKind::PanMove, |e| offset.set(e, e.action.delta.x));
    view! { <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} class="p-4 bg-accent-soft">
        <Text text={format!("Shift: {:.0}", offset.get())}/>
    </GestureDetector> }
}
```

## Ejemplo

```rust
use ffcrate::{ActionKind, ColorRole, Gesture, Node, component, hooks::Scope, view};

#[component]
fn gesture_detector(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} height={98.0}
                         padding={15.0} background_role={ColorRole::AccentSoft} radius={9.0}>
            <Text text={format!("Drag horizontally: {} px", distance.get())}/>
        </GestureDetector>
    }
}
```

## Métodos

- `Node::gestures` ( `Gesture` ) — Máscara de gesto reconocible para Node::detector .
- `gesture_config` ( `GestureConfig` ) — Condiciones de activación y composición.
- `on_gesture` ( `(Gesture, GesturePhase, u64)` ) — Acción de un gesto y fase particular.
- `on_pointer` ( `u64` ) — Acción para eventos de puntero no procesados.

### Reconocimiento

Seleccione un conjunto de gestos para la superficie. En el ejemplo se encuentran la presión, la persecución, la escalación por dos indicadores y la presión larga. La escena recibe un evento con coordenadas y, para los gestos adecuados, velocidad o escala.

### Los poros y los gestos compuestos

`GestureConfig` determina la distancia, el retraso, los intervalos de osas permitidos y el orden de los reconocedores competidores. Registra las fases necesarias a través `on_gesture`. Transmite `on_pointer`, cuando se necesita un reconocedor sobre las fases crudas del indicador.

[Rust API](/api/rust/ffcrate/struct.GestureDetector.html)
