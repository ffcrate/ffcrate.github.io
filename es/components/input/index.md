# Input

Edita una línea de texto y envía los cambios a la escena.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/input/) · [Ejemplo incorporado](/playground/embed/components/input/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let value = use_state(String::new);
    let edit = on(ActionKind::Change, |e| value.set(e, e.action.value.clone()));
    view! { <Input key={edit} action={edit} text={value.get().as_str()} placeholder="Find an order."/> }
}
```

## Ejemplo

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn input(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        query.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={9.0}>
            <Input key={edit} action={edit} accessible_name="Find a project" placeholder="Project" text={query.get().as_str()}/>
            <Text text={format!("Search: {}", query.get())}/>
        </Column>
    }
}
```

## Métodos

- `key / action` ( `u64` ) — Llave de editor y ID de evento.
- `text / placeholder` ( `impl Into<String>` ) — Significado en la construcción de la escena y una pista en un campo vacío.
- `document` ( `RichDocument` ) — Contenido con formato en los renderizadores nativos y de Canvas.

### Breve importancia

Utilice el número de pedido, la búsqueda y las notas unilaterales. Transmitir `key` y `action`, para que la edición se centre y actualice el campo de modelo necesario.

### Nombre y evento

Añade `accessible_name` o utilice Field con una firma visible. Cuando se dirige la escena recibe `ActionKind::Change` con el texto en `Action::value`. Enter puede enviar un campo de unilateral.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.input)
