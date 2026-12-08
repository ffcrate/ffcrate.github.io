# Column

Coloca los hijos en vertical con una separación común.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/column/) · [Ejemplo incorporado](/playground/embed/components/column/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Project" />
            <Text text="Printing site"/>
        </View>
    }
}
```

## Ejemplo

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn column(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column align={Align::Center} gap={8.0}>
            <Text bold={true} text="Project Atlas"/>
            <Text text="Design review"/>
            <Text color_role={ColorRole::Positive} text="Report is ready"/>
        </Column>
    }
}
```

## Métodos

- `gap` ( `f32` ) — Distancia entre nueces en píxeles lógicos.
- `align` ( `Align` ) — Alineación transversal de nudos.
- `flex` ( `f32` ) — La parte del espacio libre que un nodo recibe en el flujo padre.

### Flujo Vertical

Recoger la firma, el campo de entrada y la señal en un solo bloque. `gap` establece un intervalo entre los vecinos y `padding` deja campos a lo largo de las extremidades de toda la columna.

### Distribución de lugares

Aplica `flex(1.0)` a la zona desplazable de la columna para rellenar el espacio entre el encabezado y el pie. En una columna, `Align` controla la alineación horizontal.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.column)
