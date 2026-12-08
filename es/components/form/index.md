# Form

Agrupa campos y envía sus valores con una sola acción.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/form/) · [Ejemplo incorporado](/playground/embed/components/form/)

## JSX

```rust
use ffcrate::{ActionKind, Node, Semantic, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, field: Node) -> Node {
    let submitted = use_state(|| false);
    let submit = on_press(|e| submitted.set(e, true));
    // Browser submit and the press handler share the submit action ID.
    let submit_dom = cx.on("submit", ActionKind::Submit, |e| submitted.set(e, true));
    view! { <Form action={submit_dom} gap={10.0}>
        {field}
        <Button key={submit} action={submit} label="sending" semantic={Semantic::Submit}/>
        <Text text={if *submitted.get() { "Done" } else { "The Black" }}/>
    </Form> }
}
```

## Ejemplo

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let sent = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let save = on_press(|e| sent.set(e, draft.get().clone()));
    view! {
        <Form gap={9.0}>
            <Field key={edit} action={edit} label="Comment" value={draft.get().as_str()}/>
            <Button key={save} action={save} label="sending" enabled={!draft.get().trim().is_empty()}/>
            <Text text={format!("Submitted: {}", sent.get())}/>
        </Form>
    }
}
```

## Métodos

- `Node::form` ( `() → Node` ) — Columna semántica con forma HTML.
- `action` ( `u64` ) — identificador de la presentación del formulario web.
- `Semantic::Submit` ( `Semantic` ) — El papel del botón que envía el formulario HTML.

### Enviado

Introduzca `action` el contenedor y señala el botón `Semantic::Submit`. En la web, el formulario se envía `ActionKind::Submit`. En Canvas y en la escena nativa, procesar los botones `Press` y el campo de un solo paso `Submit` con el mismo escenario de almacenamiento.

### Datos y errores

Enviar las líneas de los campos de `ActionKind::Change` en el modelo. Al enviar, verifique el modelo, transmita el error a un determinado Field y almacena el texto introducido.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.form)
