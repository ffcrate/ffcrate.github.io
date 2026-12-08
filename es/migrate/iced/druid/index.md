# Druid / Piet → FFCrate

Marco · Necesita un adaptador

9,695 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/linebender/druid)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Data, Lens, WidgetPod` | Escena, alcance e insumos explícitos |
| `PaintCtx, Env, LifeCycle` | Gráficos, ColorRole y el efecto |

## Porta la función

Si un proyecto ha utilizado históricamente Druid, seleccione Data/Lens y Widget ciclo de vida. Coincide con la dirección modelo y Piet Painter a Canvas.

### Data, Lens and WidgetPod

Transfiera la proyección de Lens como una función de lectura y una acción de escritura. Determinar el ID del subárbol independientemente del valor.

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

Cuando se actualiza un campo, el otro panel mantiene su estado.

### Piet, Env y el Ciclo de Vida

Traducir el tema en roles, dibujar operaciones en nodos y recursos vectoriales tanto como sea posible, disparar el ciclo de vida deseado en efecto y adaptador.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Verifica los cambios**

Compare el tema, el dibujo y la liberación de recursos.

[Referencia del ejemplo](/es/libraries/theme/)

## Comprueba el resultado

Revise el cambio de estructura anidada, enfoque, clips e IMEs.

## Qué admite FFCrate

Druid y la especialidad Piet backends no están incluidos en el tiempo de ejecución.

[Documentación de FFCrate](/es/libraries/core/) · [Fuente primaria](https://github.com/linebender/druid)
