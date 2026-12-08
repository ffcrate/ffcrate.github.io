# go_router → FFCrate

Biblioteca · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `GoRoute, goNamed, pathParameters` | `file_routes!, Match::param` |
| `ShellRoute, StatefulShellRoute, redirect` | LayoutMatch, apilar en la pestaña, guardia |

## Porta la función

Match GoRoute/ShellRoute/redirect, path and query with route files nested by UI and auth gate. Verifica dos pilas independientes para tab-shell.

### Patrón y parámetros

Guardar la URL y las transiciones nombradas como funciones de construcción de direcciones. Limpiar el ajuste y comprobar antes de la solicitud.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**Verifica los cambios**

Compare la entrada directa y el ID de orden incorrecto.

### Shell, redirect and preservation

Describir qué pila es guardada para cada rama de shell. Aplicar la regla de autorización antes del enlace directo.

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

Switch pestañas, check redirect y back.

[Referencia del ejemplo](/es/libraries/routing/)

## Comprueba el resultado

Compare la URL directa, la espalda, guardar la pila de pestañas y el enlace profundo diferido después de iniciar sesión.

## Qué admite FFCrate

Los proyectiles embedidos y su restauración deben expresarse explícitamente.

[Documentación de FFCrate](/es/libraries/routing/) · [Fuente primaria](https://pub.dev/packages/go_router)
