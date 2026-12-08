# Tooltip

Muestra una ayuda breve al pasar el puntero o al enfocar con el teclado.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/tooltip/) · [Ejemplo incorporado](/playground/embed/components/tooltip/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64) -> Node {
    let id = GlobalId::new(cx.action("tooltip"));
    view! { <Tooltip id={id} anchor={anchor} text="Production in sheets"/> }
}
```

## Ejemplo

```rust
use ffcrate::{Align, GlobalId, Node, hooks::Scope, view};

fn tooltip(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column align={Align::Center}>
            <Button key={31} action={0} label="DT"/>
            <Tooltip id={GlobalId::new(32)} anchor={31} text="Time spent on this task"/>
        </Column>
    }
}
```

## Métodos

- `new` ( `(GlobalId, u64, impl Into<String>)` ) — Id. de propina, clave de anclaje y texto.
- `Node::key` ( `u64` ) — Se transmite una llave estable y explícita al ancla.

### Breve sugerencia adicional

Conexión Tooltip a la clave del botón para explicar la acción o la unidad de medición. Instrucciones necesarias para completar el formulario se colocan en el visible `Field::help`.

### Manejas de abrir

Indica el indicador o traducir el foco con la tecla. Para contenidos interactivos con botones y enlaces, utilice Popover.

[Rust API](/api/rust/ffcrate/struct.Tooltip.html)
