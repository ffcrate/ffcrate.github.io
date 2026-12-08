# Spacer

Reserva un espacio fijo o deja que ocupe el espacio sobrante.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/spacer/) · [Ejemplo incorporado](/playground/embed/components/spacer/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row>
            <Text text="Project ID"/>
            <Spacer flex={1.0}/>
            <Text text="42"/>
        </Row>
    }
}
```

## Ejemplo

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn spacer(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center}>
            <Text text="Report"/>
            <Spacer flex={1.0}/>
            <Text text="PDF" padding={7.0} background_role={ColorRole::Control}/>
        </Row>
    }
}
```

## Métodos

- `width / height` ( `f32` ) — El tamaño del intervalo fijo.
- `flex` ( `f32` ) — Share of free space along the parent axis.

### Lugar Fijo

Usa `width(20.0)` entre dos elementos de Row o `height(12.0)` dentro de Column. Usa `gap` cuando toda la agrupación tenga la misma separación.

### Lugar flexible

Uno `flex(1.0)` entre el título y el botón desliza el botón hacia el extremo. Dos intervalos flexibles con coeficientes iguales centran el contenido entre sí.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.spacer)
