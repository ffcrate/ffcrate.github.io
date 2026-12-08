# Nuxt y Nitro: FFCrate

Marco · Cobertura parcial

61,190 GitHub · estrellas nuxt al 2026-12-04. [Fuente del indicador](https://github.com/nuxt/nuxt)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `pages, layouts, route middleware` | file_routes!, LayoutMatch y verificación de acceso |
| `server/api, useFetch, runtimeConfig` | HTTP Servicio y datos SSR |

## Porta la función

Páginas separadas/paquetes, middleware, rutas del servidor y payload. Mueva el árbol del navegador por separado. Nitro HTTP y rutas del servidor se pueden guardar detrás de un API estable.

### Páginas, diseños y middleware

Coincide segmentos dinámicos y diseño descomunal. Navegue y autorice la solicitud en sus límites originales.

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

Comprobar para iniciar sesión directa sin sesión y volver a cargar después de la autorización.

### Nitro, carga y tipos generales

Guardar Nitro mientras tenga a sus consumidores. Dar al cliente sólo una configuración pública y una respuesta de estado acordada.

`http_client.rs`

```rust
use std::{collections::BTreeMap, time::Duration};

struct Request {
    method: &'static str,
    path: String,
    headers: BTreeMap<&'static str, String>,
    body: Vec<u8>,
    timeout: Duration,
}

struct Response {
    status: u16,
    body: Vec<u8>,
}

#[derive(Debug, PartialEq, Eq)]
enum Error {
    Transport(String),
    Status(u16),
}

// Supply an OS or browser adapter with your request/response semantics.
trait Http {
    fn send(&self, request: Request) -> Result<Response, String>;
}

fn load_order(http: &dyn Http, id: u64, token: &str) -> Result<Vec<u8>, Error> {
    let response = http
        .send(Request {
            method: "GET",
            path: format!("/api/orders/{id}"),
            headers: BTreeMap::from([
                ("accept", "application/json".to_owned()),
                ("authorization", format!("Bearer {token}")),
            ]),
            body: Vec::new(),
            timeout: Duration::from_secs(8),
        })
        .map_err(Error::Transport)?;
    match response.status {
        200..=299 => Ok(response.body),
        status => Err(Error::Status(status)),
    }
}
```

**Verifica los cambios**

Compare SSR status, body and redirect on the old and new paths.

## Comprueba el resultado

Comparar respuesta sin JS, SEO, redireccionar, TTL, historia de vanguardia, y pre-render para caminos dinámicos.

## Qué admite FFCrate

FFCrate SSR y la exportación estática están disponibles, nitro middleware y el estado del servidor de serialización automática no son sustituidos.

[Documentación de FFCrate](/es/guides/web/) · [Fuente primaria](https://nuxt.com/docs)
