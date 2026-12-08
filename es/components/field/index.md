# Field

Añade a un campo su etiqueta, ayuda y mensaje de validación.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/field/) · [Ejemplo incorporado](/playground/embed/components/field/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let note = use_state(String::new);
    let edit = on(ActionKind::Change, |e| note.set(e, e.action.value.clone()));
    view! { <Field key={edit} action={edit} label="Party number" value={note.get().as_str()}/> }
}
```

## Ejemplo

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn field(cx: &mut Scope<'_>) -> Node {
    let code = use_state(|| String::from("42"));
    let edit = on(ActionKind::Change, |e| {
        code.set(e, e.action.value.clone())
    });
    let valid = code.get().parse::<u64>().is_ok_and(|n| n > 0);
    view! {
        <Field key={edit} action={edit} label="Project number" required value={code.get().as_str()}
               help={if valid { "The positive whole number" } else { "" }}
               error={if valid { "" } else { "Enter a number more than zero." }}/>
    }
}
```

## Métodos

- `new` ( `(u64, u64, impl Into<String>)` ) — Key, Change action and signature.
- `value / placeholder` ( `impl Into<String>` ) — Significado e insinúe dentro de un campo vacío.
- `kind` ( `InputKind` ) — Texto, entrada numérica o calendario a la DOM.
- `required / read_only / enabled` ( `bool` ) — Edición y activación obligatorias y accesibles.
- `help / error` ( `impl Into<String>` ) — Insinuación de entrada o resultado de verificación.
- `multiline` ( `() → Field` ) — Selecciona un editor multilínea.

### La firma y el estado

Utilice Field para firmar, sugerir y errar junto a un solo campo. En DOM la firma y la descripción están vinculados al elemento y `required` se transmite al navegador.

### Significado y verificación

Salva el valor en el modelo. Transmitir `error` después de la verificación. El error sustituye la señal. `InputKind::Number` y `Date` seleccionan el tipo de campo unilateral en DOM, y la aplicación nativa verifica el valor de línea en el escenario.

[Rust API](/api/rust/ffcrate/struct.Field.html)
