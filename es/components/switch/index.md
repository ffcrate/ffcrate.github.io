# Switch

Activa o desactiva un ajuste y expón su estado actual.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/switch/) · [Ejemplo incorporado](/playground/embed/components/switch/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let sounds = use_state(|| true);
    let toggle = on_press(|e| sounds.update(e, |value| !value));
    view! { <Switch key={toggle} action={toggle} label="The sound of notifications" checked={*sounds.get()}/> }
}
```

## Ejemplo

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn switch(cx: &mut Scope<'_>) -> Node {
    let enabled = use_state(|| true);
    let toggle = on_press(|e| enabled.update(e, |value| !value));
    view! {
        <Column align={Align::Center}>
            <Switch key={toggle} action={toggle} label="Automotive Update" checked={*enabled.get()}/>
        </Column>
    }
}
```

## Métodos

- `new` ( `(U64, U64, text and bool)` ) — Clave, acción, firma y estado encendido.
- `enabled` ( `bool` ) — Le permite cambiar la configuración.

### Instant ajuste

Utilice para los parámetros como "Mostrar calificaciones".En `Press` actualice el valor de la bolla en el modelo y aplique la configuración al resto de la pantalla.

### Nombre Sostenible

La firma describe la configuración en ambos lugares. en DOM el valor se anuncia por separado a través de la semántica del interruptor.

[Rust API](/api/rust/ffcrate/struct.Switch.html)
