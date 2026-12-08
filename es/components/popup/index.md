# Popup

Abre una capa ligera junto al control que sirve de ancla.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/popup/) · [Ejemplo incorporado](/playground/embed/components/popup/)

## JSX

```rust
use ffcrate::{GlobalId, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, shown: bool) -> Node {
    if shown {
        view! {
            <Popup id={GlobalId::new(cx.action("popup"))} anchor={anchor} placement={Placement::Below}>
                <Text text="Data ready."/>
            </Popup>
        }
    } else {
        view! { <Spacer/> }
    }
}
```

## Ejemplo

```rust
use ffcrate::{ColorRole, GlobalId, Node, component, hooks::Scope, view};

#[component]
fn popup(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let trigger = on_press(|e| open.update(e, |value| !value));
    let dismiss = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| view! {
        <Popup id={GlobalId::new(28)} anchor={trigger} on_dismiss={dismiss}>
            <Text text="Design · Research · Writing" padding={12.0} background_role={ColorRole::Surface}/>
        </Popup>
    });
    view! {
        <View class="items-center">
            <Button key={trigger} action={trigger} label="Categories" />
            {layer}
        </View>
    }
}
```

## Métodos

- `new` ( `(GlobalId, u64, impl Into<Node>)` ) — ID de capa estable, clave de anclaje y contenidos.
- `placement` ( `Placement` ) — Preferido lado de la colocación del panel.
- `on_dismiss / pass_through_on_outside` ( `u64 / bool` ) — Acción de cierre y transmisión de camarilla externa.

### Anclar a un elemento

Salve la llave del botón y muestre Popup cuando se activa. La posición se calcula en relación con la zona visible de la ventana. En el ejemplo, seleccione el lado y abre la capa.

### Closado y clic externo

Procesa `on_dismiss` para quitar la capa del árbol al pulsar Escape o hacer clic fuera. `pass_through_on_outside(true)` permite que ese mismo clic active un elemento contiguo.

[Rust API](/api/rust/ffcrate/struct.Popup.html)
