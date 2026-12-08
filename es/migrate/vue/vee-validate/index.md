# VeeValidate → FFCrate

Biblioteca · Cobertura parcial

11,255 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/logaretm/vee-validate)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `useField, defineField, validateOnBlur` | Campo y estado de sucio/tocado |
| `useForm, handleSubmit, useFieldArray` | Modelo de formulario Rust, claves estables, errores |

## Porta la función

Match Field y FieldArray con claves estables, errores de ruta y valores primarios. Seleccione el modelo sucio/tocado y envíe controlador.

### Valor de campo, borrón y validación

Mantenga el texto y el tipo resultante separados. Para el borrón, regístrese la regla de verificación del momento.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Verifica los cambios**

Introduzca el valor incorrecto y verifique la reacción antes y después del cambio de enfoque.

### Plan, resultados y listas

Enlace errores del servidor al ID de campo, incluyendo grupos recurrentes. Haga un cheque local antes de enviar.

`form.rs`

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

**Verifica los cambios**

Eliminar el elemento de array y asegúrese de que los errores permanecen con el registro correcto.

[Referencia del ejemplo](/es/components/form/)

## Comprueba el resultado

Retire el elemento medio de la matriz y asegúrese de que el nombre, error y enfoque pertenecen al campo correcto.

## Qué admite FFCrate

Los circuitos de comprobación y las respuestas asincrónicas son realizados por el modelo de aplicación.

[Documentación de FFCrate](/es/components/form/) · [Fuente primaria](https://vee-validate.logaretm.com/)
