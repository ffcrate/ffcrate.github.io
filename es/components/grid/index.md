# Grid

Distribuye el contenido en una cuadrícula con columnas de ancho fijo o proporcional.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/grid/) · [Ejemplo incorporado](/playground/embed/components/grid/)

## JSX

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, cells: Vec<Node>) -> Node {
    view! {
        <Grid columns={[Track::Pixels(112.0), Track::Fr(1.0)]} gap={10.0}>{cells}</Grid>
    }
}
```

## Ejemplo

```rust
use ffcrate::{Node, Track, hooks::Scope, view};

fn grid(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Grid columns={[Track::Pixels(112.0), Track::Fr(1.0)]} gap={10.0}>
            <Text text="Plan"/>
            <Text text="90 items"/>
            <Text text="Facts"/>
            <Text text="87 items"/>
        </Grid>
    }
}
```

## Métodos

- `columns` ( `Iterable<Track>` ) — Especifica el tamaño y el número de columnas.
- `Track::Pixels / Track::Fr` ( `f32` ) — Tamaño en píxeles lógicos o fracción del ancho restante.
- `gap` ( `f32` ) — La brecha entre células y filas.

### Columnas fixas y de la parte

Separe la anchura fija bajo el número de línea y da el resto a la descripción. Las líneas `Fr(1.0)` y `Fr(2.0)` dividen el resto en proporción uno a dos.

### La altura de la línea

Los núcleos subyacentes rellenan las células por orden. El renderero nativo utiliza la altura del contenido más alto en la línea. Para los registros con categorías y títulos, utilice la tabla.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.grid)
