# Expo Router → FFCrate

Biblioteca · Cobertura parcial

12,051,432 npm · descargas expo-router para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-router)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `app, _layout.tsx, [id].tsx` | `file_routes!, LayoutMatch, recognize` |
| `router.push, router.replace, Tabs` | Modelo de navegación y pestañas |
| `Stack.Protected, Link, initialRouteName` | DeepLinks y verificación de rutas |

## Porta la función

Coincide con las aplicaciones, llamadas diseño, segmentos dinámicos, pilas y rutas seguras. Pase las URL externas a través del enlace profundo registrado y los parámetros a través de la API tipo.

### Archivos, configuraciones y diseños

Guardar segmentos públicos y diseño. Grupos de ruta, página predeterminada y coincidencia de ID tipo explícitamente.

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

Una URL directa abre el contenido y la cáscara deseados.

### Transiciones, fichas y devoluciones

Seleccione cuándo crear un nuevo registro y cuándo reemplazar el primero. Cada pestaña tiene su estado de pila.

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

Cuando vuelva después de reemplazar, compruebe la ausencia de la página anterior.

[Referencia del ejemplo](/es/libraries/routing/)

### Rutas protegidas y dipllinks

Compruebe el tipo y el contenido de la URL externa. Mantenga la URL de la pantalla de espera hasta que inicie sesión, y la autorización API en el servidor.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Verifica los cambios**

Repita el inicio frío y vuelva del navegador cerrado.

## Comprueba el resultado

Verifique el reenvío de enlaces, rutas dentro de la pestaña, lanzamiento de autorización abierta y SSR para una URL pública.

## Qué admite FFCrate

Hay rutas primitivas. NativeTabs, guardias, y algunos diseños de diseño varían por API.

[Documentación de FFCrate](/es/libraries/routing/) · [Fuente primaria](https://docs.expo.dev/router/introduction/)
