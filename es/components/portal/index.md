# Portal

Mueve contenido montado a una capa de la misma ventana y conserva su estado con un GlobalId estable.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/portal/) · [Ejemplo incorporado](/playground/embed/components/portal/)

## JSX

```rust
use ffcrate::{GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, floating: bool, editor: Node) -> Node {
    let id = GlobalId::new(cx.action("editor"));
    let layer = floating.then(|| Layer::anchored(anchor, Placement::Below));
    view! { <Portal id={id} layer={layer}>{editor}</Portal> }
}
```

## Ejemplo

```rust
use ffcrate::{Align, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn portal(cx: &mut Scope<'_>) -> Node {
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));
    view! {
        <Column align={Align::Center} gap={12.0}>
            <Button key={move_it} action={move_it} label="Moving the field"/>
            <Portal id={GlobalId::new(34)} layer={layer}>
                <Input key={33} width={205.0} placeholder="Blackness at transfer"/>
            </Portal>
        </Column>
    }
}
```

## Métodos

- `new` ( `(GlobalId, impl Into<Node>)` ) — ID y contenido de subárbol portátil.
- `layer` ( `Layer` ) — Salida en la capa de posición predeterminada.
- `Layer::anchored / Layer::centered` ( `(u64, Placement) / ()` ) — Posición relativa al ancla o centro de la ventana.

### Transferencia del editor existente

Introduce la escena, transporta en una capa y hacia atrás. Mantenga el mismo `GlobalId` y las claves dentro del subtipo. Qué rango de escena crea ahora Portal, puede cambiar.

### Fronteras de identidad

Uno `GlobalId` indica un solo subtipo en la ventana. Seleccione un lugar de salida en la imagen. `Layer::anchored` conecta el contenido de salida con el cuello y `Layer::centered` lo coloca en el centro.

[Rust API](/api/rust/ffcrate/struct.Portal.html)
