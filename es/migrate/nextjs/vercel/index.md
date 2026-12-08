# Vercel Platform → FFCrate

Servicio · Necesita un adaptador

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `vercel.json, rewrites, output` | Exportaciones estaticas y reglas HTTP |
| `Serverless Functions, Edge, env` | servidor endpoint y configuración |

## Porta la función

Identifique el tiempo de ejecución de bordes/nodos, encabezados, redirigidos y caminos de activos públicos. Exportación estática puede ser alojada en hospedaje estático, SSR corre con su servicio con la misma URL.

### Hosting, estática y redirecciona

Guardar el camino canónico y reescribir para SPA. Lugar de manipulador SSR donde se puede ejecutar el host de la aplicación.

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

Abrir un camino profundo sin una transición previa.

[Referencia del ejemplo](/es/libraries/web/)

### Funciones y secretos del servidor

Deje la configuración solo servidor en el tiempo de ejecución y compruebe API routing independientemente de la interfaz de usuario.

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

Compruebe la solicitud fría y asegúrese de que no hay secretos en las exportaciones de clientes.

## Comprueba el resultado

Comprobar la reescritura de reescritura, correcto Contenido-Type WASM, cache-control, desconexión de red y enlaces directos.

## Qué admite FFCrate

SSR/edge específico de Vercel API e ISR permanecen en el backend existente.

[Documentación de FFCrate](/es/guides/web/) · [Fuente primaria](https://vercel.com/docs)
