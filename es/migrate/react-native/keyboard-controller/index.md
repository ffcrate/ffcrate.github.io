# Controlador de teclado → FFCrate

Biblioteca · Se puede mover

3,769 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/kirillzyusko/react-native-keyboard-controller)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `KeyboardStickyView, KeyboardChatScrollView` | `KeyboardStickyView, KeyboardChatScrollView` |
| `KeyboardAwareScrollView, useKeyboardHandler` | `ScrollView, KeyboardStickyView, viewport` |

## Porta la función

Recoge el formulario en KeyboardStickyView, utiliza KeyboardChatScrollView para chat. Guarda el ancla de la lista cuando agrega mensajes y limita el crecimiento del campo.

### compositor y chat pegajosos

Identificar el único propietario de la compensación del teclado, enviar mensajes y borradores a claves estables.

`keyboard.rs`

```rust
use ffcrate::{KeyboardChatScrollView, KeyboardStickyView, Node, view};

fn conversation(messages: impl IntoIterator<Item = Node>, draft: &str) -> Node {
    KeyboardChatScrollView::new(701, messages)
        .gap(6.0)
        .with_composer(KeyboardStickyView::new(
            view! { <Field key={702} action={703} label="Message" value={draft} /> },
        ))
        .into()
}
```

**Verifica los cambios**

Focus a continuación, escondite interactivo y doscroll check on iOS y Android .

### Forma y campos complejos

Para eventos de teclado, utilice las mediciones de host, limite el crecimiento de campo a la altura. Marque el desplazamiento anidado del campo de texto.

`text_area.rs`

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

**Verifica los cambios**

Introduzca muchas líneas en la parte inferior de la forma y pergamino dentro del campo.

[Referencia del ejemplo](/es/components/text-area/)

## Comprueba el resultado

Revise el ascensor suave en ambos hosts móviles, cambio IME, ocultación interactiva y rotación de dispositivos.

## Qué admite FFCrate

Considere el comportamiento del teclado de un sistema operativo particular y la versión API host.

[Documentación de FFCrate](/es/libraries/controls/) · [Fuente primaria](https://kirillzyusko.github.io/react-native-keyboard-controller/)
