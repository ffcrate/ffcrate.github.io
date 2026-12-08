# Slot

Sustituye la pantalla hija y conserva montados el diseño que la rodea y sus hooks.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/slot/) · [Ejemplo incorporado](/playground/embed/components/slot/)

## JSX

```rust
use ffcrate::{GlobalId, Node, View, component, hooks::Scope, routing::Slot, view};

#[component]
fn example(cx: &mut Scope<'_>, route: &View, page: Node) -> Node {
    let id = GlobalId::new(cx.action("outlet"));
    Slot::new(id).render(cx.model(), route, (), page, |_, outlet| {
        view! { <Column gap={12.0}>
            <Text text="Accountability" bold={true}/>
            {outlet}
        </Column> }
    })
}
```

## Ejemplo

```rust
use ffcrate::{GlobalId, Node, View, component, hooks::Scope, routing::Slot, view};

#[component]
fn route_slot(cx: &mut Scope<'_>) -> Node {
    let details = use_state(|| false);
    let switch = on_press(|e| details.update(e, |value| !value));
    let route = if *details.get() {
        "/details/"
    } else {
        "/overview/"
    };
    let view = View {
        window: cx.window(),
        route: route.into(),
    };
    let title = if *details.get() {
        "Project Atlas details"
    } else {
        "Project overview"
    };
    let page = view! { <Text text={title} bold/> };
    let shell_title = knob(cx, "slot", "label");
    let shell = Slot::new(GlobalId::new(45)).render(cx.model(), &view, (), page, |_, outlet| {
        view! {
            <Column gap={10.0}>
                <Text text={shell_title} bold/>
                <Input key={46} placeholder="Enter the note in the common panel."/>
                {outlet}
            </Column>
        }
    });
    view! {
        <Column gap={10.0}>
            {shell}
            <Button key={switch} action={switch} label="Change the screen"/>
        </Column>
    }
}
```

## Métodos

- `Slot::new` ( `GlobalId` ) — Stable common shell ID in the window.
- `render` ( `model, view, inputs, page, layout` ) — Establece la página en el contenedor de distribución general.
- `dispatch` ( `model, action, commands, layout` ) — Transmite acciones a la zona de gancho de conchas.

### La cubierta general

Coloca el encabezado, el menú o el editor junto a `outlet`. Pasa una página nueva al cambiar la ruta y conserva el mismo `GlobalId` para el diseño compartido.

### Fronteras de la actualización

FFCrate reutilizará la cubierta construida hasta que coincidan sus entradas y los valores del modelo leído. Si el punto de menú activo afecta a la apariencia de la cubierta, transmita en `inputs`. En el ejemplo, introduzca una nota y cambia la pantalla.

### Navegación de archivos

Exporta la función `layout` de `_layout.rs` y insertar el traslado Slot en el árbol. `Match::render_layouts` insertará las cubiertas en los catálogos. En la historia de archivos, la transición Summary y Details almacena el cuadro, el cuadro y el recorrido de ambos revistas.

[Rust API](/api/rust/ffcrate/routing/struct.Slot.html)
