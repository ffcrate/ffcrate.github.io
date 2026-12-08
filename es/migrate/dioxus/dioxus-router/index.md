# Dioxus Router → FFCrate

Biblioteca · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Routable, Route, Layout` | file_routes!, reconocer y escribir parámetro |
| `Link, use_navigator, navigation history` | `Link, NavigationStack, deep links` |

## Porta la función

Match Routable enum, outlet, y use_navigator con archivos de ruta, argumentos escritos, y NavigationStack.

### Tipos, enum y rutas anidadas

Guardar la forma URL y el mapeo de la ruta, no depende de la compatibilidad macro. Mover diseños anidados a través de las ramas.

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

Comprobar 404, por ciento de parámetros y segmento anidado.

### Enlace y Navigator

Compare la copia de pila/ventana, el navegador de vuelta y la barra de direcciones.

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

Chequee empuje, reemplace y restablezca el registro anterior.

[Referencia del ejemplo](/es/libraries/routing/)

## Comprueba el resultado

Compruebe el diseño del nido, la parte posterior, interoperar el enlace profundo y guardar la configuración.

## Qué admite FFCrate

Dioxus árbol de enrutamiento y macro no son directamente compatibles con FFCrate .

[Documentación de FFCrate](/es/libraries/routing/) · [Fuente primaria](https://dioxuslabs.com/learn/0.7/essentials/router/)
