# Pressable

Haz que el contenido personalizado responda a pulsaciones y al teclado.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/pressable/) · [Ejemplo incorporado](/playground/embed/components/pressable/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let press = on_press(|e| count.update(e, |n| n.saturating_add(1)));
    view! { <Pressable key={press} action={press} class="p-3 rounded-lg bg-control ripple">
        <Text text={format!("Press: {}", count.get())}/>
    </Pressable> }
}
```

## Ejemplo

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn pressable(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let confirm = on_press(|e| done.update(e, |checked| !checked));
    let note = if *done.get() {
        "Verified"
    } else {
        "Press the card."
    };
    view! {
        <Pressable key={confirm} action={confirm} class="p-3 bg-accent-soft rounded-lg ripple">
            <Text text={note}/>
        </Pressable>
    }
}
```

## Métodos

- `action` ( `u64` ) — Activación por puntero o teclado.
- `enabled` ( `bool` ) — Si el nodo está involucrado en el procesamiento de las acciones.
- `ripple` ( `Color` ) — El color del efecto apremiante. `ripple` Elija sobre el tema.

### Contenido Propriado

Haga una tarjeta de clic con una imagen y dos firmas. Añadir un nombre claro a través `accessible_name`, si el texto visible no está disponible o no está marcado.

### Presión y gestos

Procesar `Press` en el escenario. La presión se confirma al liberar el indicador. El parente de rotación toma la rotación que se inicia. Para los límites y las fases individuales, conectar GestureDetector.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.pressable)
