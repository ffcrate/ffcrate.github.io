# Next.js → FFCrate

Porta una URL y anota qué datos llegan del servidor y qué acciones se ejecutan en el navegador.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `app/page.tsx, [id], layout.tsx` | `file_routes!, recognize, render_layouts` |
| `Server / Client Components, hydration` | DOM Session, imagen del servidor |
| `use server, route.ts, cookies` | Contrato de servidor HTTP y adaptador UI |
| `fetch cache, revalidateTag, router.refresh` | política explícita de caché e invalidación |
| `output: export, middleware, redirects` | Exportación de FFCrate y enrutamiento HTTP |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Archivos de página, dinámicas y diseño

Keep the public route and pass the matched id into the page. Both views render the same heading from that parameter.

```tsx
export default async function OrderPage(
  { params }: { params: Promise<{ id: string }> },
) {
  const { id } = await params;
  return <h1>Order {id}</h1>;
}
```

`route_title.rs`

```rust
fn order_page(id: &str) -> ffcrate::Node {
    ffcrate::view! { <Heading level={1} text={format!("Order {id}")}/> }
}
```

**Verifica los cambios**

Open /orders/42 with the route registered. Verify the heading Order 42 and separately check the host's missing-route response.

### SSR, Límites de Clientes e Hidratación

Mover la construcción HTML basada en modelos y dar al cliente la misma instantánea pública.Los eventos del cliente se ejecutan después de descargar Wasm .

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

Compare el encabezado y los datos antes de la JS y después de la hidratación, incluyendo el blindaje.

[Referencia del ejemplo](/es/libraries/web/)

### Acciones del servidor y manipuladores de rutas

Dejar mutaciones del servidor, sesión y autorización en el servidor, manejar el estado de HTTP y error de aplicación, y transferir la imagen de forma segura a SSR.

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

Check 401, 403, récord de conflicto y reabierto de ruta.

### Fetch, Revalidate and Relevance

Anota qué claves y eventos actualizan los datos del servidor y la vista del navegador. Descarta respuestas obsoletas e invalida de forma explícita la caché del servidor.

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

Después de grabar, actualice sólo el orden y prueba deseados para una respuesta tardía.

### Statics, SPA y liberación

Contenido estático separado, datos de usuario y proxies. Guardar redirecciones y códigos de estado donde el servidor los sirve.

**Verifica los cambios**

Apague la red después de su primera visita y sólo compruebe las páginas públicas acordadas.

[Referencia del ejemplo](/es/libraries/web/)

143,948 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/vercel/next.js)

## Comparación con FFCrate

### HTML y la escena del cliente

#### `Next.js`

Next.js combina componentes de servidor y clientes alrededor de rutas y diseños App Router.

[Documentación del proyecto](https://nextjs.org/docs/app/getting-started/server-and-client-components)

#### FFCrate

FFCrate utiliza una escena tipo Rust para el servidor HTML y el cliente DOM. La misma pantalla se puede elevar en un host nativo con un adaptador HTTP separado.

[Documentación de FFCrate](/es/guides/web/)

### Preparación de artefactos web

#### `Next.js`

Next.js admite las reglas de exportación de ruta estática y montaje patentado.

[Documentación del proyecto](https://nextjs.org/docs/app/guides/static-exports)

#### FFCrate

FFCrate empaca rutas estáticas, Wasm, Assets y Service Worker, y para un proyecto simple, pueden ser hospedados en alojamiento estático.

[Documentación de FFCrate](/es/libraries/web/)

## Anota el comportamiento original

Invent App/Pages Router, RSC, Server Actions, cookies, ISR y middleware. Establecer encabezados y HTML para una URL pública.

## Porta la vista

Ejecute la URL seleccionada a través del servidor/proxy a la página FFCrate SSR. Mover los componentes compartidos a Escena.El primer render del estado se obtiene a través del mismo contrato que potencia Wasm.

## Datos y anfitrión

Dejar las acciones del servidor, revalidación, procesamiento de sesión y las teclas API en la capa del servidor, explícitamente prefetch, exportación estática y límites de datos personalizados.

## Compara las dos versiones

Compare el estado y los encabezados, URL directa abierta sin JS, hidratación, autorización redirigir y modo offline para los recursos públicos solamente.

[Documentación del proyecto](https://nextjs.org/docs/app/guides/migrating)

## Bibliotecas y herramientas

- [Playwright](/es/migrate/nextjs/playwright/index.md)
- [Tailwind CSS](/es/migrate/nextjs/tailwind/index.md)
- [React Router](/es/migrate/nextjs/react-router/index.md)
- [TanStack Query](/es/migrate/nextjs/tanstack-query/index.md)
- [Zod](/es/migrate/nextjs/zod/index.md)
- [SWR](/es/migrate/nextjs/swr/index.md)
- [Reacter componentes del servidor / acciones del servidor](/es/migrate/nextjs/server-components/index.md)
- [Vercel Platform](/es/migrate/nextjs/vercel/index.md)
