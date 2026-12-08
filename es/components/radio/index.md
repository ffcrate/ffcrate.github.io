# Radio

Muestra una opción en un grupo de selección exclusiva.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/radio/) · [Ejemplo incorporado](/playground/embed/components/radio/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, selected: bool) -> Node {
    let choose = on_press(|e| e.model.set("section", "offset"));
    view! { <Radio key={choose} action={choose} label="Offset printing" checked={selected}/> }
}
```

## Ejemplo

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn radio(cx: &mut Scope<'_>) -> Node {
    let selected = use_state(|| false);
    let choose = on_press(|e| selected.set(e, true));
    view! {
        <Column align={Align::Center}>
            <Radio key={choose} action={choose} label="Design" checked={*selected.get()}/>
        </Column>
    }
}
```

## Métodos

- `new` ( `(U64, U64, text and bool)` ) — Clave, acción, firma y signo de elección.
- `enabled` ( `bool` ) — ¿Se puede activar la opción?

### Una opción

Radio dibuja un punto de la colección. Para la colección completa, seleccione RadioGroup, transmita a cada punto el ID y almacena el ID seleccionado en el modelo.

### Punto desactivado

Si una acción no está disponible, deja visible la etiqueta y establece `enabled(false)`. Usa `Action::target` en el manejador del grupo para identificar la acción.

[Rust API](/api/rust/ffcrate/struct.Radio.html)
