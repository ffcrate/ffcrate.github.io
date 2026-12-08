# Decompose → FFCrate

Biblioteca · Cobertura parcial

2,887 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/arkivanov/Decompose)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `ChildStack, ComponentContext` | `NavigationStack + Scope` |
| `StateKeeper, InstanceKeeper, backHandler` | Modelo público de instantánea y transición |

## Porta la función

Coincide con la pila de niños, el guardián de instancias y el guardián del estado. Transfiera el ID de cada niño a NavigationStack y escriba datos de recuperación serializados.

### Destino y contextos infantiles

La configuración del objeto del niño se traduce en la vista y los parámetros, y la identidad en la clave de la instancia.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**Verifica los cambios**

Abra el mismo objetivo dos veces y compare la condición.

[Referencia del ejemplo](/es/libraries/routing/)

### Recuperación y transición inversa

Escriba los campos serializados y la versión. Recuperar y construir mangos de tiempo de ejecución por separado.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Verifica los cambios**

Simula la muerte del proceso y la apertura de un niño previamente activo.

## Comprueba el resultado

Revise la pila de muerte del proceso, guarde un borrador de un niño inactivo y cancele las tareas remotas del niño.

## Qué admite FFCrate

Necesitas tu propio modelo de persistencia y adaptador de ciclo de vida. La biblioteca descompuesta no funciona en FFCrate.

[Documentación de FFCrate](/es/libraries/routing/) · [Fuente primaria](https://arkivanov.github.io/Decompose/)
