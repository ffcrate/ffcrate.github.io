# flutter_hooks → FFCrate

Biblioteca · Cobertura parcial

3,327 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/rrousselGit/flutter_hooks)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `HookWidget, useState, useMemoized` | `Scope, use_state, use_memo` |
| `useEffect, useTextEditingController` | use_effect , ElementRef y limpieza |

## Porta la función

Mover el usoEstado/usoMemoizado/usoEffect/useRef como se desee. Controlador de animación, controlador de desplazamiento y propietario de enfoque son reemplazados por interfaces de plataforma FFCrate.

### HookWidget, useState and useMemoized

Reemplaza el almacenamiento de pedido de llamada con ranuras nombradas, dependiendo de si enciende cualquier entrada cambiante.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**Verifica los cambios**

Añada un nuevo nodo visual y compruebe el estado antiguo.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### useEffect, controlador y deseche

Divide el controlador de entrada por valor de campo y comandos de host imperativos, vincular la limpieza de suscripción externa a efecto.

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

Compruebe el foco y la no suscripción después de salir.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Revise la secuencia de efectos, limpieza y uso de ref después de desmontar.

## Qué admite FFCrate

No es compatible con ganchos Dart y ganchos de controlador listos.

[Documentación de FFCrate](/es/libraries/hooks/) · [Fuente primaria](https://pub.dev/packages/flutter_hooks)
