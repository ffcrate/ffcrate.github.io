# .NET MAUI Shell → FFCrate

API y estándares · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `GoToAsync, Routing.RegisterRoute, QueryProperty` | file_routes!, reconocer y DTO |
| `ShellItem, ShellSection, PopAsync` | NavigationStack a la zona |

## Porta la función

Coincide URIs, jerarquía de ruta, flyout y pestañas con las teclas FFCrate. Mover una ruta a un host existente, mantener el resto de los grupos en las pilas separadas.

### Rutas y consultas

Restaurar la URL exacta y la bolsa de parámetro acordada con comprobación de tipo.No transferir objetos Shell a Rust ABI.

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

Compruebe la entrada directa con parámetro válido e inválido.

### Tabs, pilas y retornos

Distribuir las pilas de pestañas según el estado, determinar los comandos de retorno para cada profundidad y diálogo temporal.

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

Cambiar la ficha y volver a la posición anterior.

[Referencia del ejemplo](/es/libraries/routing/)

## Comprueba el resultado

Revise la pila de atrás, enlace diferido, recuperación de pestañas y orden de suscripción.

## Qué admite FFCrate

FFCrate no crea un nativo .NET MAUI Shell. Implementar la plantilla de panel en Nodo.

[Documentación de FFCrate](/es/libraries/routing/) · [Fuente primaria](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/)
