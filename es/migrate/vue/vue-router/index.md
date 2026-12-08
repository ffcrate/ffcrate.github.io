# Vue Router → FFCrate

Biblioteca · Se puede mover

4,715 estrellas GitHub · Vue Router 4 en 2026-12-04. [Fuente del indicador](https://github.com/vuejs/router)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `createRouter, path, useRoute` | `file_routes!, recognize` |
| `RouterView, beforeEach, KeepAlive` | `LayoutMatch, NavigationStack, guard` |

## Porta la función

Adjuntar caminos, salida anidada y parámetros a la tabla de ruta de FFCrate y Slot. Almacene los scripts desde antesCada uno como un cheque en el router de aplicación.

### Rutas y parámetros

Guardar la especificidad de las rutas, el parámetro tipo y el 404. Rutas nombradas, organizar las funciones de formación de enlaces.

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

Compare intersecciones de ruta estática y dinámica.

### RouterView, Guards and Back

Describir qué página está pasando por la transición y qué cheque está bloqueando el login. KeepAlive exprese los datos de instancia en la pila.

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

Cancelar la entrada de guardia y comprobar la historia.

[Referencia del ejemplo](/es/libraries/routing/)

## Comprueba el resultado

Compruebe el camino base, cambiar el parámetro para el mismo caso, guardia e historia.

## Qué admite FFCrate

Los componentes de descarga y el Vue de mantenimiento son reemplazados por la gestión de la identidad de pantalla en NavigationStack.

[Documentación de FFCrate](/es/libraries/routing/) · [Fuente primaria](https://router.vuejs.org/guide/)
