# StickySidebar

Mantén la barra lateral en el borde del área visible al desplazar el contenido.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/sticky-sidebar/) · [Ejemplo incorporado](/playground/embed/components/sticky-sidebar/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, filters: Node, results: Node) -> Node {
    view! {
        <Row class="gap-4">
            <StickySidebar key={cx.action("filters")} width={180.0} spacing={(12.0, 12.0)}>
                {filters}
            </StickySidebar>
            <View class="flex-1">{results}</View>
        </Row>
    }
}
```

## Ejemplo

```rust
use ffcrate::{Node, hooks::Scope, view};

fn sticky_sidebar(cx: &mut Scope<'_>) -> Node {
    let count = knob(cx, "sticky-sidebar", "rows")
        .parse::<u16>()
        .unwrap_or(18);
    let height = knob(cx, "sticky-sidebar", "height")
        .parse::<f32>()
        .unwrap_or(210.0);
    let filters: Vec<_> = (1..=9)
        .map(|i| view! { <Text text={format!("Filter {i}")} height={20.0}/> })
        .collect();
    let results: Vec<_> = (1..=count)
        .map(|i| view! { <Text text={format!("Entry {i}")} height={28.0}/> })
        .collect();
    view! {
        <ScrollView key={11} height={height}>
            <Row gap={10.0}>
                <StickySidebar key={12} spacing={(6.0, 6.0)} width={103.0}>
                    <View class="p-2 bg-control" gap={6.0}>{filters}</View>
                </StickySidebar>
                <View class="flex-1 gap-2">{results}</View>
            </Row>
        </ScrollView>
    }
}
```

## Métodos

- `new` ( `(u64, impl Into<Node>)` ) — Stable non-zero key and arbitrary panel contents.
- `spacing` ( `(f32, f32)` ) — Salidas desde los bordes superiores e inferiores de la zona de desplazamiento visible.
- `Node::width` ( `f32` ) — Ancho de panel después de la conversión a Nodo.

### Escorpión general con resultados

Descargue el revisto hacia abajo hacia los filtros inferiores. Cuando se desciende, el panel se mueve de inmediato junto con el revisto hasta que su parte superior se fija. Al final del revisto, la sección límite lleva el panel junto con él.

### Panel corto y largo

Incluye filtros compactos para comparar el comportamiento. Ponga el panel lateral en una célula extendida Row o Grid con resultados. La altura de la célula determina el límite de movimiento.

[Rust API](/api/rust/ffcrate/struct.StickySidebar.html)
