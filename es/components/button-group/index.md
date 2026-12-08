# ButtonGroup

Agrupa botones contiguos sin compartir sus acciones.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/button-group/) · [Ejemplo incorporado](/playground/embed/components/button-group/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, previous: u64, next: u64) -> Node {
    view! {
        <ButtonGroup>
            <Button key={previous} action={previous} label="Back to"/>
            <Button key={next} action={next} label="Next."/>
        </ButtonGroup>
    }
}
```

## Ejemplo

```rust
use ffcrate::{Align, BuiltinIcon, Node, component, hooks::Scope, view};

#[component]
fn button_group(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 2_i32);
    let down = on_press(|e| count.update(e, |n| (n - 1).max(0)));
    let up = on_press(|e| count.update(e, |n| n.saturating_add(1)));
    view! {
        <Column align={Align::Center} gap={9.0}>
            <ButtonGroup>
                <Button key={down} action={down} label="Decrease" icon={BuiltinIcon::Minus}/>
                <Button key={up} action={up} label="Increase" icon={BuiltinIcon::Plus}/>
            </ButtonGroup>
            <Text text={format!("Instances: {}", count.get())}/>
        </Column>
    }
}
```

## Métodos

- `new` ( `Iterable<Button>` ) — Botones en orden de grupo visual.
- `Button::selected` ( `bool` ) — Marca el botón activo cuando el grupo controla el modo.

### Acciones relacionadas

El grupo coloca los botones en una sola línea con un mínimo de vidrio y angulos rectos. Es adecuado para la transición entre las grabaciones o las herramientas conjuntamente ubicadas.

### Llaves y acciones

Cada botón debe definir una clave única y su propio ID de acción. Mantenerse el estado de elección en el modelo y transmitir `selected` un determinado botón. Para elegir la opción de exclusión con la navegación de teclado general, use RadioGroup.

[Rust API](/api/rust/ffcrate/struct.ButtonGroup.html)
