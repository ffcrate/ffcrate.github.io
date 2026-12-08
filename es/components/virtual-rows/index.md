# VirtualRows

Renderiza el tramo visible de una lista de altura fija por fila con un diseño de fila propio.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/virtual-rows/) · [Ejemplo incorporado](/playground/embed/components/virtual-rows/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, rows: Vec<Node>) -> Node {
    let key = cx.action("rows");
    view! { <VirtualRows key={key} row_height={42.0} overscan={4}>{rows}</VirtualRows> }
}
```

## Ejemplo

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

## Métodos

- `row_height` ( `f32` ) — Tamaño de cadena fija a lo largo del eje de desplazamiento.
- `overscan` ( `usize` ) — Una reserva de filas antes y después del área visible.
- `children` ( `Iterable<Node>` ) — Marcando cada línea.

### Contenido propio de la línea

Transmitir a través de `children` tarjetas compactas, células o botones. Tome `row_height` con el contenido más alto para que las líneas vecinas mantengan el mismo paso.

### Fronteras de la virtualización

La escena transmite el árbol de todas las líneas. El despliegue y la deslizamiento se realizan para las líneas visibles y la reserva. Las claves de los nódulos interactivos se extraen de la ID de registro.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.virtual_rows)
