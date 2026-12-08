# Skeleton

Reserva el espacio que ocupará el contenido mientras se carga.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/skeleton/) · [Ejemplo incorporado](/playground/embed/components/skeleton/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, loading: bool) -> Node {
    if loading {
        view! { <Skeleton width={150.0} height={18.0}/> }
    } else {
        view! { <Text text="Data uploaded"/> }
    }
}
```

## Ejemplo

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn skeleton(cx: &mut Scope<'_>) -> Node {
    let loading = use_state(|| true);
    let toggle = on_press(|e| loading.update(e, |value| !value));
    let (content, label) = if *loading.get() {
        (
            view! {
                <Column align={Align::Start} gap={8.0}>
                    <Skeleton width={139.0}/>
                    <Skeleton width={98.0}/>
                </Column>
            },
            "Finish the charging",
        )
    } else {
        (view! { <Text text="The summary is ready"/> }, "Load again")
    };
    view! {
        <Column align={Align::Center} gap={12.0}>
            {content}
            <Button key={toggle} action={toggle} label={label}/>
        </Column>
    }
}
```

## Métodos

- `height / width` ( `f32` ) — El tamaño de la tapa para el elemento futuro.
- `radius` ( `f32` ) — Redondeo. Para una tapa redonda, establece la anchura y la altura iguales.

### Conservación de tamaño

Desmarca los enlaces en los mismos lugares donde aparezcan el título, el texto y la imagen. En el ejemplo, desactivar la carga y ver cómo los enlaces se cambian por el contenido.

### Animación y semántica

La imagen nativa y la imagen web tienen en cuenta la preferencia de movimiento reducido. El estado de descarga se puede anunciar por texto cerca de la zona. El mismo encanto está oculto del árbol de disponibilidad DOM.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.skeleton)
