# AndroidX Navegación → FFCrate

Biblioteca · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `NavHost, composable(), navArgument` | file_routes!, ruta y tipo de cheque |
| `popBackStack, SavedStateHandle` | NavigationStack and Refurbished Model |

## Porta la función

Reescribir los destinos de gráficos, argumentos, mango del estado guardado y el sistema de vuelta a las rutas y NavigationStack. Guardar filtros de App Link e identificadores para el inicio frío.

### NavGraph y argumentos de la ruta

Divide la configuración del gráfico en las rutas de archivos, el diseño y la lectura explícita del parámetro.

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

Compruebe el ajuste obligatorio y 404.

### SavedStateHandle and Android Back

Transmitir el estado de grabación a su clave de instancia. Guardar el botón de hardware y el procesamiento de activación del sistema por separado.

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

Compruebe de nuevo con la pantalla restaurada después del reinicio.

[Referencia del ejemplo](/es/libraries/routing/)

## Comprueba el resultado

Ejecute el reinicio, el enlace profundo a la pantalla anidada y el sistema de vuelta con un teclado abierto.

## Qué admite FFCrate

La espalda predictiva y la serialización automática de saveStateHandle requieren verificación y un adaptador.

[Documentación de FFCrate](/es/libraries/routing/) · [Fuente primaria](https://developer.android.com/guide/navigation)
