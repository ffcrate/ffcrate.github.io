# Angular Router → FFCrate

Biblioteca · Cobertura parcial

7,426,634 npm · @angular/router downloads para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@angular/router)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Routes, :id, RouterOutlet` | `file_routes!, recognize, layout` |
| `canActivate, resolve, Router.navigate` | Verificación de los gastos, recursos, transición |

## Porta la función

Mueva el árbol de la ruta, los guardias, el resolver y la salida para los caminos y la ventana/establo.La capa de autorización debe conocer la ruta restaurada y manejar la navegación al actualizar la sesión.

### Configuración y salida anidada

Mover segmentos y ordenar 404. Parámetros de consulta de procesos como parte de la URL, escriba los parámetros de ruta.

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

Abra la URL adjunta directamente y compruebe el diseño.

### Guardia, resolución y redireccionamiento

Guardar los permisos y la descarga obligatoria hasta que esté listo, y aplicar el resultado sólo a la instancia de ruta activa.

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

Cancelar la transición pendiente y comprobar que la escena anterior ha sobrevivido.

## Comprueba el resultado

Comprueba el canDeactivar para forma, URL anidada, recargar en SSR y redirigir después de iniciar sesión.

## Qué admite FFCrate

Auto boot Los módulos de la ruta angular y los guardias DI no se realizan en Rust.

[Documentación de FFCrate](/es/libraries/routing/) · [Fuente primaria](https://angular.dev/guide/routing)
