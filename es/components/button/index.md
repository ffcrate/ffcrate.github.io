# Button

Activa una acción con un botón de texto o icono y muestra la carga mientras se ejecuta.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/button/) · [Ejemplo incorporado](/playground/embed/components/button/)

## JSX

```rust
use ffcrate::{ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let enabled = use_state(|| true);
    let run = on_press(|e| enabled.set(e, false));
    view! {
        <Button key={run} action={run} label="Start exporting"
                variant={ButtonVariant::Primary} enabled={*enabled.get()}/>
    }
}
```

## Ejemplo

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

## Métodos

- `new` ( `(u64, u64, impl Into<String>)` ) — La tecla de botón, Identificar la acción de prensa y el texto visible.
- `variant` ( `ButtonVariant` ) — El color y el peso visual de la acción.
- `size / shape` ( `ButtonSize / ButtonShape` ) — Densidad y forma. Pill y Plaza también están disponibles.
- `enabled / loading` ( `bool / bool` ) — Disponibilidad y finalización pendiente.
- `selected` ( `bool` ) — El valor actual del comando conmutado.
- `leading / trailing` ( `Node` ) — El icono antes o después de la firma.
- `touch_target` ( `bool` ) — Aumenta el área de prensa mínima.
- `align_content` ( `Align` ) — Posición horizontal de texto e iconos dentro del botón.

### Opciones

Seleccione `Primary` para la acción principal, `Secondary` o `Outline` para los botones vecinos, `Ghost` para la acción de bajo peso visual y `Danger` para la eliminación.

### Tamaño y entrada sensorial

Los tamaños están disponibles de `Xs` a `Xl` con una altura de 22, 26, 32, 38 y 44 píxeles lógicos. La propiedad `touch_target` aumenta el área hasta 48. Para botones de toda la anchura, utilice una ancha Column. Para una anchura fija, especifique la propiedad `width` en la etiqueta Button.

### Condiciones

`loading(true)` mantiene visible el texto e impide repetir la acción antes de que termine. `enabled(false)` desactiva la acción y atenúa el botón. Pasa el estado actual de una acción conmutada mediante `selected`.

### Iconos y uso del teclado

Usa `leading` o `trailing` para colocar el icono antes o después del texto. Para un botón que solo muestra un icono, pasa `icon={<Icon …/>}` y proporciona un nombre accesible en `label`. En la web y en el escritorio, Intro y la barra espaciadora activan el botón.

[Rust API](/api/rust/ffcrate/struct.Button.html)
