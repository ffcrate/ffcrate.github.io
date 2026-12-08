# iced_aw → FFCrate

Biblioteca · Cobertura parcial

694 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/iced-rs/iced_aw)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Modal, FloatingElement, ContextMenu` | `Dialog, Popup, Portal` |
| `NumberInput, SelectionList, Tabs` | Campo, Seleccione, modelo de pestaña |

## Porta la función

Desmontar las pestañas, el selector de fechas y la tarjeta utilizada. Compare los ajustes y eventos con componentes FFCrate, y opciones de diseño comunes con roles semánticos.

### Elementos de modulación y desplegable

Reduzca la visibilidad, el ancla y el cierre a un modelo explícito. Cuando mueva el editor, guarde GlobalId.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**Verifica los cambios**

Abra en la parte superior de otro panel y compruebe para el retorno de enfoque.

[Referencia del ejemplo](/es/components/dialog/)

### Número de entrada, selecciónLista y pestañas

Mueva los límites de número, paso y estado inicial. Cambiar las pestañas como una acción de un área separada.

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

Introduzca el valor fuera del rango permisible y vuelva a la pestaña anterior.

## Comprueba el resultado

Compruebe la dirección de la Tab, el tamaño de los campos, la selección de fecha por las flechas y el cierre de la capa modal.

## Qué admite FFCrate

Los widgets y la configuración son diferentes. Compruebe las opciones por separado.

[Documentación de FFCrate](/es/libraries/controls/) · [Fuente primaria](https://github.com/iced-rs/iced_aw)
