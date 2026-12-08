# Capas superpuestas

Ancla un panel emergente o un tooltip a un control, abre un diálogo modal o mueve contenido montado a un portal.

Plataformas — macOS · Windows · Web.

Una capa emergente elige su posición según el ancla y los límites de la ventana. El diálogo modal contiene el foco de Tab y lo restaura al cerrarse.

Usa un `GlobalId` estable al mover contenido montado en la misma ventana. `Scope::render_retained` reutiliza el subárbol si las entradas son iguales.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-gallery
```

En Layers, coloca la carpeta, haga clic en Move Editor y verifique si el texto y el cuadro se han guardado.

## JSX

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={8.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Inline / portal"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

## Rust API

### Overleigh

- [`Dialog`](/api/rust/ffcrate/struct.Dialog.html) capa Modal con enfoque limitado.
- [`Popup`](/api/rust/ffcrate/struct.Popup.html) - Una capa pop-up junto al ancla.
- [`Popover`](/api/rust/ffcrate/struct.Popover.html) - Panel de punta con cabecera.
- [`Tooltip`](/api/rust/ffcrate/struct.Tooltip.html) - Una punta al enfocarse o apuntar.

### Transporte y ubicación

- [`Portal`](/api/rust/ffcrate/struct.Portal.html) Montar el nudo en un árbol o en una capa separada.
- [`GlobalId`](/api/rust/ffcrate/struct.GlobalId.html) La identidad del componente entre los padres de la misma ventana.
- [`Placement`](/api/rust/ffcrate/enum.Placement.html) Posición preferida del panel relativa al ancla.
- [`Scope::render_retained`](/api/rust/ffcrate/hooks/struct.Scope.html#method.render_retained) Mantiene la vista calculada a las entradas adecuadas.

## Limitaciones

- Uno GlobalId corresponde a un ejemplar activo en la ventana. Al transferir, conserve el tipo de nodo y las claves claras.
