# TextArea

Edita varias líneas. El campo crece hasta el límite y desplaza el texto sobrante en su interior.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/text-area/) · [Ejemplo incorporado](/playground/embed/components/text-area/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let comment = use_state(String::new);
    let edit = on(ActionKind::Change, |e| comment.set(e, e.action.value.clone()));
    view! { <TextArea key={edit} action={edit} height={120.0} text={comment.get().as_str()}/> }
}
```

## Ejemplo

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn text_area(cx: &mut Scope<'_>) -> Node {
    let note = use_state(|| String::from("Review the layout\nCheck the item count"));
    let edit = on(ActionKind::Change, |e| {
        note.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={8.0}>
            <Field key={edit} action={edit} label="Note of" multiline value={note.get().as_str()}/>
            <Text text={format!("Lines: {}", note.get().lines().count())}/>
        </Column>
    }
}
```

## Métodos

- `height` ( `f32` ) — Altura inicial del área multilínea.
- `text / document` ( `String / RichDocument` ) — Contenido inicial ordinario o formateado.
- `action` ( `u64` ) — Actualizar la línea y el evento del editor por clave.

### Longa introducción

Seleccione TextArea para comentarios de tiempo múltiple. Actualizar el valor guardado a través de `Change`. En el formulario, use un botón de envío separado para que Enter permanezca en una nueva línea.

### Un escenario formado

Pasa `RichDocument` para mostrar texto con formato, enlaces y objetos en línea en Canvas o en una escena nativa. En el DOM, el área de texto usa un elemento HTML textarea.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.text_area)
