# SvelteKit → FFCrate

Marco · Cobertura parcial

20,936 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/sveltejs/kit)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `+page, +layout, +error` | file_routes!, reconocer y caer |
| `load, +page.server, actions` | Contrato HTTP, Recursos e imagen cliente |

## Porta la función

Eliminar +layout/+page, carga, acciones y prerender. Las páginas se mueven por URL, forman acciones al límite del servidor, estado de diseño al propietario de la escena individual.

### Archivos, diseño y error

Guardar la configuración y el contenido del diseño general. Asignar al servidor el estado HTTP correcto y el contenido del error.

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

Abra un enlace directo con un parámetro válido e inválido.

### Carga, forma acciones y SSR

Mueva la descarga de SSR y el manejador de formularios de forma independiente. En la UI, maneje explícitamente pendiente, error y repetición.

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

Compruebe el formulario sin JS y después de descargar Wasm si es parte del producto.

## Comprueba el resultado

Compare Presentar sin JS y en SPA, errores de validación, estado redireccionado y devoluciones.

## Qué admite FFCrate

El procesamiento de carga y acción servidor SvelteKit no puede sustituirse automáticamente.

[Documentación de FFCrate](/es/guides/web/) · [Fuente primaria](https://svelte.dev/docs/kit/introduction)
