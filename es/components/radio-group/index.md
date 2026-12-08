# RadioGroup

Mantén una selección en el grupo y permite cambiar de opción con las flechas.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/radio-group/) · [Ejemplo incorporado](/playground/embed/components/radio-group/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let night = use_state(|| false);
    let morning = on_press(|e| night.set(e, false));
    let evening = on_press(|e| night.set(e, true));
    view! {
        <RadioGroup key={cx.action("project")} label="Project">
            <Radio key={morning} action={morning} label="Morning." checked={!*night.get()}/>
            <Radio key={evening} action={evening} label="Nighttime" checked={*night.get()}/>
        </RadioGroup>
    }
}
```

## Ejemplo

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn radio_group(cx: &mut Scope<'_>) -> Node {
    let downtime = use_state(|| false);
    let production = on_press(|e| downtime.set(e, false));
    let stoppage = on_press(|e| downtime.set(e, true));
    view! {
        <RadioGroup key={22} label="Indicator">
            <Radio key={production} action={production} label="Completed" checked={!*downtime.get()}/>
            <Radio key={stoppage} action={stoppage} label="Pending" checked={*downtime.get()}/>
        </RadioGroup>
    }
}
```

## Métodos

- `new` ( `(U64, text, Iterable<Radio>)` ) — Clave de grupo, nombre y opciones en orden de navegación.
- `Radio::enabled` ( `bool` ) — Excludes the switched-off option from the group keyboard navigation.

### Un modelo de elección

Define `checked` cada Radio comparando con el ID de la opción seleccionada. Cuando haga clic, escriba el ID para que los indicadores se actualizen simultáneamente.

### teclado

En DOM el grupo ocupa una posición en la orden Tab. Los disparos mueven el foco y la selección por las opciones disponibles. Dale un nombre al grupo, por ejemplo, "Index".

[Rust API](/api/rust/ffcrate/struct.RadioGroup.html)
