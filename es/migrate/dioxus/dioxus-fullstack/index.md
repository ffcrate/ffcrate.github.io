# Dioxus Fullstack → FFCrate

APIs y estándares Necesita un adaptador

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `#[server], server context, fullstack` | puerto HTTP y servidor |
| `SSR, hydration, server_cached` | DOM SSR y modelo inicial |

## Porta la función

Dejar el servidor Rust funciona por separado, exportarlos a través de la URL habitual y DTO. Recoger SSR FFCrate con el mismo payload, check build y cumplimiento del estado del cliente.

### Funciones de servidor y auth

Mover la URL y el contrato corporal, guardar autorización y procesamiento de estado. Una interfaz le permite utilizar diferentes adaptadores de la SSR y el cliente.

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

Comprueba la ausencia de una sesión y la falta de disponibilidad del servidor.

### HTML, hidratación y datos

Seleccione una instantánea inicial pública y teclas estables. Cache en el servidor, limite el área de consulta o seguro contenido compartido.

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

Compare HTML, hidratación y dos sesiones diferentes.

[Referencia del ejemplo](/es/libraries/web/)

## Comprueba el resultado

Compruebe las cookies y 401, la reconexión, la apertura de URL directa y el desajuste de hidratación.

## Qué admite FFCrate

El mecanismo server_fn, la serialización automática y los ganchos del servidor Dioxus no son importados.

[Documentación de FFCrate](/es/guides/web/) · [Fuente primaria](https://dioxuslabs.com/learn/0.7/essentials/fullstack/)
