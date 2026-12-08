# Nuxt → FFCrate

Elige una ruta Nuxt y conserva su modo de renderizado, datos iniciales y URL.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `pages/[id].vue, NuxtLayout, useRoute` | `file_routes!, LayoutMatch, recognize` |
| `useAsyncData, refreshNuxtData` | Recursos, secuencia de solicitudes |
| `server/api, runtimeConfig, routeRules` | HTTP API y configuración del servidor |
| `defineNuxtPlugin, useState, route middleware` | Servicios, alcance, política itineraria |
| `ClientOnly, payload, prerender` | DOM session, initial Model, fallback |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Páginas, diseños y parámetros

Keep the public route and pass the matched id into the page. Both views render the same heading from that parameter.

```vue
<script setup lang="ts">
const route = useRoute();
</script>

<template>
  <h1>Order {{ route.params.id }}</h1>
</template>
```

`route_title.rs`

```rust
fn order_page(id: &str) -> ffcrate::Node {
    ffcrate::view! { <Heading level={1} text={format!("Order {id}")}/> }
}
```

**Verifica los cambios**

Open /orders/42 with the route registered. Verify the heading Order 42 and separately check the host's missing-route response.

### useAsyncData y datos relevantes

Determinar los parámetros clave, el momento de la toma inicial y el comportamiento de la solicitud repetida. Guardar la firma de la operación actual en el modelo de pantalla.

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

Cambia el ajuste antes de que la solicitud esté completada, y luego espera ambas respuestas.

### Datos de Nitro y servidor

Deje las variables de entorno interno en el servidor, envíe la proyección pública a la UI. Especifique el estado, los encabezados y el cuerpo de cada ruta.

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

Asegúrese de que el 401 y el partido de redireccionamiento y la construcción pública no contenga variables servidor.

### Plugins, Status y Middleware

Transfiera las inyecciones a los servicios de Rust. Separar la fuente del estado para la SSR. Realizar cheques de seguridad en el host y servidor correctos.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Verifica los cambios**

Sustituir el API en la prueba y comprobar las diferentes credenciales.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Hidratación y pre-renderización

Sólo iniciar funciones de cliente después de montar. Prerender URLs públicas con el mismo idioma y datos que el navegador leerá.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**Verifica los cambios**

Compruebe las mismas firmas antes y después de Wasm y la transición directa cuando la red está deshabilitada.

[Referencia del ejemplo](/es/libraries/web/)

61,190 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/nuxt/nuxt)

## Comparación con FFCrate

### Páginas HTML y archivo

#### `Nuxt`

Nuxt enlaza páginas, diseños y cargas SSR en un único ecosistema Vue.

[Documentación del proyecto](https://nuxt.com/docs)

#### FFCrate

FFCrate enlaces tipo Rust rutas a Escena y genera la misma interfaz para nativo y Web. exportación HTML e hidratación están disponibles para la web.

[Documentación de FFCrate](/es/guides/web/)

### Transición entre pantallas

#### `Nuxt`

Nuxt mantiene un diseño común y carga los datos de la ruta a través de sus composables.

[Documentación del proyecto](https://nuxt.com/docs/4.x/getting-started/data-fetching)

#### FFCrate

FFCrate almacena una captura de pantalla en NavigationStack y permite la separación entre un modelo limpio, un cargador de arranque y un host individual.

[Documentación de FFCrate](/es/libraries/routing/)

## Anota el comportamiento original

Escriba páginas, reglas de ruta, puntos finales Nitro, usoAsyncData, payload y servidor redirige para una sola página.

## Porta la vista

Coincide con las páginas en el router de archivo FFCrate. Dar el HTML del FFCrate SSR host el mismo origen y crear la misma imagen primaria para el DOM/ Wasm .

## Datos y anfitrión

Eliminar Nuxt servidor/api al antiguo servicio HTTP o contrato, guardando caché y encabezados. Separar el estado del navegador y servidor, actualizar datos y el manejo de errores.

## Compara las dos versiones

Realice consultas con y sin cookies, compare la transición pre-render y el cliente, jugar la carga útil y la caducidad TTL.

[Documentación del proyecto](https://nuxt.com/docs)

## Bibliotecas y herramientas

- [Tailwind CSS](/es/migrate/nuxt/tailwind/index.md)
- [Nuxt y Nitro](/es/migrate/nuxt/nuxt/index.md)
- [Vitesta](/es/migrate/nuxt/vitest/index.md)
- [Pinia](/es/migrate/nuxt/pinia/index.md)
- [Vue Router](/es/migrate/nuxt/vue-router/index.md)
- [Vue I18n](/es/migrate/nuxt/vue-i18n/index.md)
