# Material angular / CDK → FFCrate

Biblioteca · Cobertura parcial

25,053 GitHub · Material y estrellas CDK a 2026-12-04. [Fuente del indicador](https://github.com/angular/components)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `MatFormField, MatSelect, MatTable` | `Field, Select, ffcrate-table` |
| `Overlay, FocusMonitor, MatDialog` | Equipos de Popup/Popover, Dialog y Focus |

## Porta la función

Describir campos de formularios, superposición/portal, menú, pestaña y pergamino virtual. Para la mesa de CDK y DragDrop, ver ffcrate-table y ffcrate-dnd . Características y densidad de la capa temática.

### Campo de formulario, selección y tabla

Mueva la etiqueta, la pista, el filtro y la selección. Para una tabla, establezca el modelo de columna y los tipos por separado.

`select.rs`

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, hooks::Scope, view};

fn select(cx: &mut Scope<'_>) -> Node {
    let key = cx.action("lines");
    let options = [
        SelectOption::new(1, "Design"),
        SelectOption::new(2, "Research"),
        SelectOption::new(3, "Writing"),
    ];
    let picker = Select::new(key, cx.action("choose"), "Category", &options).searchable(true);
    // The picker routes every event kind to the same action ID.
    for kind in [
        ActionKind::Press,
        ActionKind::Change,
        ActionKind::ItemPress,
        ActionKind::Key,
    ] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

**Verifica los cambios**

Seleccione la opción desde el teclado y compruebe la descripción del error.

[Referencia del ejemplo](/es/components/select/)

### CDK Overlay, a11y y enfoque

Reemplazar el portal con un límite de capa y un enfoque. Coordinar Escape, fondo y volver al gatillo.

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

Echa un vistazo a la pestaña, Escape y dos capas anidadas.

[Referencia del ejemplo](/es/components/dialog/)

## Comprueba el resultado

Compruebe el enfoque y Escapar en superposición, etiqueta / ligamentos de terror, arrastrar y soltar validación cuando se almacena.

## Qué admite FFCrate

CDK tiene primitivos sin cabeza con sus propios especificos, y cada combinación compleja es una historia separada.

[Documentación de FFCrate](/es/libraries/layers/) · [Fuente primaria](https://material.angular.dev/)
