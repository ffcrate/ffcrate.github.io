# React Router → FFCrate

Biblioteca · Se puede mover

56,660 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/remix-run/react-router)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `createBrowserRouter, useParams, path params` | `file_routes!, recognize, Match::param` |
| `Outlet, index route, useOutletContext` | `_layout.rs, LayoutMatch, Context` |
| `loader, action, redirect, errorElement` | Contrato de ruta, Resultado, Suspense |
| `Link, useNavigate, replace, back` | Enlace, NavigationStack, Historia del sistema |

## Porta la función

Mantén la URL y parámetros de ruta y consulta en la tabla de rutas. Carga datos en un servicio y guarda el estado de carga de cada pantalla en la escena.

### Ruta, Params y No Encontrados

Establezca la ruta /orders/:id/ desde el archivo orders/[id].rs y compruebe para convertir el parámetro antes de descargar. En el punto final del navegador, deje el código de respuesta 404 para páginas desconocidas.

```tsx
import { createBrowserRouter, useParams } from "react-router";

function Order() {
  const { id } = useParams();
  return <h1>Order {id}</h1>;
}

export const router = createBrowserRouter([
  { path: "/", element: <h1>Orders</h1> },
  { path: "/orders/:id", element: <Order /> },
  { path: "*", element: <h1>Page not found</h1> },
]);
```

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

Open /orders/1042/, /orders/no-id/ y ruta al azar.

### Diseño y condición embedidos

Ponga el título y el contexto comunes en el diseño de la rama. Cree la rama del índice por separado. El contexto para la escena del niño debe ser proporcionado al enviar.

`context.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

**Verifica los cambios**

Vaya entre las páginas infantiles y compruebe el borrador general.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Loader, Action and Redirection

Mueva la descarga a Widget listo y enviar la acción por separado. HTTP redirige el estado de regreso del host web.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**Verifica los cambios**

Comprobar el error de descarga, la presentación exitosa y el cambio de URL después de 303.

### Enlace, Transiciones y Retroceder

Elija reemplazar el registro o añadir a la pila. La Web requiere una dirección y un navegador de vuelta, y el nativo requiere una clave de copia.

`navigation_stack.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn navigation_stack(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let root = knob(cx, "navigation-stack", "start").to_owned();
    let stack_name = format!("storybook-nav:{root}");
    let next = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).push(e.model, "details");
    });
    let previous = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, &stack_name, &root);
    stack.render(|screen| {
        if stack.can_pop() {
            view! {
                <Column gap={10.0}>
                    <Text text="Project Atlas"/>
                    <Button key={previous} action={previous} label="Back to"/>
                </Column>
            }
        } else {
            view! {
                <Column gap={10.0}>
                    <Text text={screen.route()}/>
                    <Input key={screen.key(1)} placeholder="Black before the passage"/>
                    <Button key={next} action={next} label="Opening details"/>
                </Column>
            }
        }
    })
}
```

**Verifica los cambios**

Después de reemplazar, no debe haber una pantalla intermedia en la historia.

[Referencia del ejemplo](/es/components/navigation-stack/)

## Comprueba el resultado

Abre la URL anidada directamente. Comprueba una redirección, vuelve con Atrás y recarga para comprobar la hidratación.

## Qué admite FFCrate

Las rutas de archivo y NavigationStack cubren la resolución de rutas y el estado de cada visita. Porta los loaders y actions de React Router a tu capa de datos y servidor.

[Documentación de FFCrate](/es/libraries/routing/) · [Fuente primaria](https://reactrouter.com/start/modes)
