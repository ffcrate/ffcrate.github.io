# Solid Router → FFCrate

Biblioteca · Cobertura parcial

1,333 estrellas GitHub al 2026-12-04. [Fuente del indicador](https://github.com/solidjs/solid-router)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Router, Route, useParams` | file_routes!, LayoutMatch y Match:::param |
| `useNavigate, query, action` | Recursos, transición y contrato HTTP |

## Porta la función

Compare el patrón de URL, los parámetros y los ganchos de datos. Descargue los datos por separado del edificio del árbol y fije las solicitudes dependientes sobre el cambio de la clave de la ruta.

### Ruta, params y diseño

Guardar segmentos dinámicos y retroceso. Crear un diseño genérico separado de páginas que necesitan borrador guardado.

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

Abre la URL directamente, luego cambia la ruta del niño.

### Actividades de consulta y navegación

Compruebe el resultado actualizado de la fuente con la llave de ruta. Puede cancelar la solicitud anterior, pero la interfaz de usuario todavía revisa el ID.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Verifica los cambios**

Vuelve al momento de cargar.

## Comprueba el resultado

Compruebe la transición anidada con la opción, cancelar la descarga anterior y SSR directa.

## Qué admite FFCrate

El seguimiento de los recursos de grano fino y la precarga de Solid Router tienen su propia semántica.

[Documentación de FFCrate](/es/libraries/routing/) · [Fuente primaria](https://docs.solidjs.com/solid-router)
