# Checkbox

Muestra el estado marcado, desmarcado o mixto, por ejemplo en «Seleccionar todo».

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/checkbox/) · [Ejemplo incorporado](/playground/embed/components/checkbox/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let archived = use_state(|| false);
    let toggle = on_press(|e| archived.update(e, |value| !value));
    view! { <Checkbox key={toggle} action={toggle} label="Enable the archive" state={*archived.get()}/> }
}
```

## Ejemplo

```rust
use ffcrate::{Align, CheckState, Node, component, hooks::Scope, view};

#[component]
fn checkbox(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let toggle = on_press(|e| checked.update(e, |value| !value));
    view! {
        <Column align={Align::Center} gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Verify item count" state={*checked.get()}/>
            <Checkbox key={41} action={0} label="Part of the operations are ready." state={CheckState::Mixed}/>
            <Checkbox key={42} action={0} label="The report is closed." state={true} enabled={false}/>
        </Column>
    }
}
```

## Métodos

- `new` ( `(u64, u64, text, impl Into<CheckState>)` ) — Clave, acción, firma y estado.
- `CheckState` ( `Unchecked / Checked / Mixed` ) — Tres estados del indicador: el DOM utiliza valores falsos, verdaderos y mixtos.
- `enabled` ( `bool` ) — Cambiar la disponibilidad.

### Elección Independiente

Mantenga el colchón en el modelo. En `Press` calcular el valor y transmitirlo en el siguiente render. Algunas colchones en la forma se pueden cambiar independientemente.

### Estadía mixta

Ver `CheckState::Mixed` en la lista de la sección de la lista cuando se selecciona una parte de las líneas. La regla de clic siguiente determina la aplicación, por ejemplo, seleccionar todo si sólo se selecciona una parte.

[Rust API](/api/rust/ffcrate/struct.Checkbox.html)
