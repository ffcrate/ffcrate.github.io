# React Hook Form → FFCrate

Biblioteca · Cobertura parcial

44,933 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/react-hook-form/react-hook-form)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `register, Controller, defaultValues` | Campo, ActionKind:::Cambio, modelo de forma |
| `resolver, formState.errors, handleSubmit` | Rust - comprobación y devolución de errores en los campos |
| `useFieldArray, setFocus` | Línea de llave estable, ElementRef |

## Porta la función

Coincide campos con Campo/Introducción y estado de forma. Mueva errores sucios/tocados, sincronizados y asincrónicos, y asigne claves de identificación de cadena a la lista.

### Registro y campos gestionados

Pass the same save callback. Both fields accept a positive decimal integer and enable Save only when the value is valid.

```tsx
import { useForm } from "react-hook-form";

export function Quantity({ save }: { save: (value: number) => void }) {
  const form = useForm<{ draft: string }>({ mode: "onChange", defaultValues: { draft: "" } });
  const valid = (draft: string) => /^\+?\d+$/.test(draft) && +draft > 0 && +draft <= 4_294_967_295;
  return <>
    <label>Quantity <input {...form.register("draft", { validate: valid })} /></label>
    <button disabled={!form.formState.isValid} onClick={form.handleSubmit(values => save(+values.draft))}>
      Save
    </button>
  </>;
}
```

`quantity_submit.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};
#[component]
fn quantity_form(cx: &mut Scope<'_>, save: impl Fn(u32)) -> Node {
    let draft = use_state(String::new);
    let edit = on(ActionKind::Change, |e| draft.set(e, e.action.value.clone()));
    let value = draft.get().parse::<u32>().ok().filter(|value| *value > 0);
    let submit = on_press(|_| value.into_iter().for_each(save));
    view! {
        <View>
            <Field action={edit} label="Quantity" value={draft.get()}/>
            <Button action={submit} label="Save" enabled={value.is_some()}/>
        </View>
    }
}
```

**Verifica los cambios**

Enter 0, invalid text, then 3. Check that Save is only enabled for 3 and calls save once.

### Reglas, resolución y errores

Disuelva errores sincronizados, validación remota y reacción a someter. Cuando sea asincrónico, compruebe la versión del proyecto.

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

Ejecute dos cheques seguidos. Una respuesta anticuada no debe marcar un nuevo valor.

[Referencia del ejemplo](/es/components/form/)

### Conjuntos de campo y enfoque

Escoge la identidad de la línea que es diferente de su posición. Almacene su valor y errores junto con la clave, aplique el enfoque después de la construcción.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Verifica los cambios**

Eliminar la primera línea y comprobar los errores y enfoque posteriores.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Envíe valores vacíos, elimine la fila media del array y compruebe una respuesta de validación asinc obsoleta.

## Qué admite FFCrate

Los controles y la semántica están listos. El motor de circuito, los campos anidados y la cartografía automática de errores requerirá su propio código.

[Documentación de FFCrate](/es/components/form/) · [Fuente primaria](https://react-hook-form.com/)
