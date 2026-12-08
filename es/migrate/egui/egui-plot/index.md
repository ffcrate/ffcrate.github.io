# egui_plot → FFCrate

Biblioteca · Cobertura parcial

494 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/emilk/egui_plot)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `PlotPoints, Line, Legend` | ffcrate-charts y serie preparada |
| `PlotUi, PlotBounds, allow_zoom` | GestureDetector, Parámetros Gráficos, Herramienta |

## Porta la función

Traducir serie, mirador y zoom en ffcrate-charts . Poner snap/hover y leyenda en eventos, mapear el sistema de coordenadas.

### Serie, ejes y firmas

Diluir los IDs de serie estables y la configuración de eje actual. Transmitir los números al gráfico después de calcular y filtrar el modelo de dominio.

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

Compare el orden de puntos, rango y comportamiento de ruptura de datos.

### Pan, zoom y punta de herramientas

Establezca las reglas para la compatibilidad de escala/translated and desplazarse. El formato de la firma está ligado a la escala y local.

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

Compruebe la rueda/dr, el reset y el rango vacío.

[Referencia del ejemplo](/es/components/gesture-detector/)

## Comprueba el resultado

Compruebe los valores en los límites de rango, precisión rápida, aumento, reajuste, NaN y larga serie.

## Qué admite FFCrate

Los tipos gráficos y el rendimiento de GPU deben ser comparados con el escenario exacto del usuario.

[Documentación de FFCrate](/es/api/#ffcrate-charts) · [Fuente primaria](https://docs.rs/egui_plot/latest/egui_plot/)
