# Row

Coloca los hijos uno al lado del otro y alínéalos en el eje transversal.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/row/) · [Ejemplo incorporado](/playground/embed/components/row/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, caption: &str) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text="Parts"/>
            <Spacer class="flex-1" />
            <Text text={caption}/>
        </Row>
    }
}
```

## Ejemplo

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn row(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={12.0}>
            <Text bold={true} text="Project Atlas"/>
            <Spacer flex={1.0}/>
            <Text color_role={ColorRole::Positive} text="in work"/>
        </Row>
    }
}
```

## Métodos

- `align` ( `Align` ) — Alineación vertical dentro de una fila.
- `gap` ( `f32` ) — Interval entre elementos vecinos.
- `child / children` ( `Node / collection Node` ) — El orden de los elementos corresponde al orden de adición.

### El flujo horizontal

Coloca los símbolos, los nombres y los botones en una red. Para suscripciones con iconos, utilice `Align::Center`, para que los elementos de diferentes alturas tengan un medio vertical común.

### Adaptación por ancho

Toma una firma `flex(1.0).wrap(true)`, si tiene que ocupar el resto de la línea y se transporta. Para varias líneas con columnas comunes, utilice Grid.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.row)
