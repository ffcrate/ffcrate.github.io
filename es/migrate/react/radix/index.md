# Radix Primitives → FFCrate

Biblioteca · Cobertura parcial

19,779 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/radix-ui/primitives)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `open/onOpenChange, Portal, asChild` | `Dialog/Popover, Layer, GlobalId` |
| `FocusScope, onEscapeKeyDown, onPointerDownOutside` | Comandos de enfoque, reglas de capa |

## Porta la función

Transfer managed opening, triggers and containers to Dialog/Popover/Tooltip and Layer/Portal. map focus, nesting and closing outside the area.

### Apertura y portal controlados

Deje que el estado de apertura pertenece al padre, reemplace el apego asChild con un disparador claro y un ID de portal.

`layers.rs`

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

**Verifica los cambios**

Transfiere el editor al portal y a la espalda, ahorrando el valor.

[Referencia del ejemplo](/es/libraries/layers/)

### Teclado, FocusScope y DismissableLayer

Escribe el orden de enfoque, bloqueo de fondo y las reglas de cierre con un clic desde el exterior para cada capa.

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

Check Escape, Tab, Touch y volver a enfocar al gatillo original.

[Referencia del ejemplo](/es/components/dialog/)

## Comprueba el resultado

Check Escape, retorno de enfoque, capas superpuestas, toque y transfiera un GlobalId a Portal.

## Qué admite FFCrate

Los patrones de las partes componentes FFCrate son diferentes. Atributos DOM AsChild y selectores de CSS Radix necesitan ser reemplazados.

[Documentación de FFCrate](/es/libraries/layers/) · [Fuente primaria](https://www.radix-ui.com/primitives/docs/overview/introduction)
