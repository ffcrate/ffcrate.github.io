# Icon

Dibuja un glifo de un conjunto tipado con el tamaño y el color elegidos.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/icon/) · [Ejemplo incorporado](/playground/embed/components/icon/)

## JSX

```rust
use crate::ControlIcon;
use ffcrate::{IconSize, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row gap={7.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::M}/>
            <Text text="Verified"/>
        </Row>
    }
}
```

## Ejemplo

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

## Métodos

- `Node::icon` ( `impl IconGlyph` ) — El valor del enum de un conjunto de iconos.
- `icon_size` ( `IconSize` ) — Tamaño del glifo de Xs a Xl.
- `color_role` ( `ColorRole` ) — El color del glifo monocromo.

### Glifos tipizados

Importa un enum de un paquete generado de iconos y transmite el valor específico a `Node::icon`. El tipo almacena el código de símbolo y la familia de letras, por lo que dos conjuntos se pueden utilizar en una sola pantalla.

### El color y el nombre disponible

`icon_size` muestra el tamaño y los límites al mismo tiempo. el color se define como el papel del tema. la icona sin texto acompañante se llama o se coloca en `Button::icon` con el nombre de acción.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.icon)
