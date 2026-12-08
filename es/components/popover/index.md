# Popover

Muestra un panel con encabezado y contenido interactivo junto a un ancla.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/popover/) · [Ejemplo incorporado](/playground/embed/components/popover/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, content: Node) -> Node {
    let id = GlobalId::new(cx.action("summary"));
    view! { <Popover id={id} anchor={anchor} label="Project summary">{content}</Popover> }
}
```

## Ejemplo

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn popover(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let trigger = on_press(|e| open.update(e, |value| !value));
    let dismiss = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Popover id={GlobalId::new(29)} anchor={trigger} label="Project Atlas" on_dismiss={dismiss}>
                <Text text="87 items completed"/>
            </Popover>
        }
    });
    view! {
        <View class="items-center">
            <Button key={trigger} action={trigger} label="Project details" />
            {layer}
        </View>
    }
}
```

## Métodos

- `new` ( `(GlobalId, key, name and other words Node` ) — Auto-capa, ancla, nombre y contenido.
- `placement` ( `Placement` ) — Parte relativa al ancla.
- `on_dismiss` ( `u64` ) — Solicitud de cerrar el panel.

### Detalles junto a la grabación

Mostrar un breve resumen o acciones relacionadas junto al botón. Dar al panel un título y contenido compacto.

### Estadía de la capa

Mantenga el estado de apertura en la escena y elimina Popover por acción `on_dismiss`. Para confirmar que requiere una respuesta antes de volver al fondo, utilice Dialog.

[Rust API](/api/rust/ffcrate/struct.Popover.html)
