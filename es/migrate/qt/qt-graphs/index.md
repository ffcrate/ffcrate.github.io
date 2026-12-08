# Gráficos Qt → FFCrate

Biblioteca · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `GraphsView, LineSeries, ValueAxis` | ffcrate-charts y serie preparada |
| `GraphsView gestures, Q3D scatter` | GestureDetector, gráfico 2D o adaptador GPU |

## Porta la función

Adjuntar series, ejes, firmas y selección de usuarios a tipos ffcrate-chart. Eliminar la agregación de puntos del árbol de componentes.

### Series, Axes y Legend

Transfiera los IDs de serie, firmas y rangos del gráfico al modelo. Prepare los puntos antes de llamar al renderizado.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Verifica los cambios**

Compare el rango con el punto negativo y la serie vacía.

### Opciones, giros y pistas

Guardar la selección y el pan/zoom como acciones separadas. Mantener la vista 3D detrás de un renderizado especializado.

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

Compruebe la prueba de golpe y cancelar el movimiento en el borde.

[Referencia del ejemplo](/es/components/gesture-detector/)

## Comprueba el resultado

Compare rangos, brechas de datos, rendimiento de las palancas y longitud de serie.

## Qué admite FFCrate

Para gráficos tridimensionales y tonos Qt especializados, proporcione su propia superficie.

[Documentación de FFCrate](/es/api/#ffcrate-charts) · [Fuente primaria](https://doc.qt.io/qt-6/qtgraphs-index.html)
