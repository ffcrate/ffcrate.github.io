# hielo de las islas → FFCrate

API y estándares · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `canvas::Program, Frame, Geometry` | Vector/Canvas y el estado de la escena |
| `Cursor, canvas::Cache, Program::update` | GestureDetector, instantánea de estado e invalidación explícita |

## Porta la función

Desmontar Program::draw /actualizar, mapa geométrico y mapeo de interacción. Transfiera la geometría a Vector/Canvas, vincule los límites a un puerto de visión específico.

### Programa y capas de lienzos

Para gráficos interactivos, mantenga la transformación en el modelo.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**Verifica los cambios**

Compare las coordenadas de los nodos en tamaño y DPI alto.

[Referencia del ejemplo](/es/components/icon/)

### Courier, cache and invalidation

Aclarar el sistema de coordenadas dentro del lienzo. Desactivar el patrón cuando los datos cambian, no cada vez que el cursor se mueve sin acción.

`gesture_detector.rs`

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

**Verifica los cambios**

Compruebe la prueba de golpe y cancelar fuera de Canvas.

[Referencia del ejemplo](/es/components/gesture-detector/)

## Comprueba el resultado

Revise la arrastre y el zoom alrededor del cursor, el tamaño, el rocío y la limpieza de caché.

## Qué admite FFCrate

Su oleoducto Iced y su backend de pintura siguen siendo incompatibles con las API.

[Documentación de FFCrate](/es/api/#ffcrate-graphics) · [Fuente primaria](https://docs.iced.rs/iced/widget/canvas/index.html)
