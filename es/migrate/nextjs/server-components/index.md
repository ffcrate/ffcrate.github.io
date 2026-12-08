# React Server Components / Server Actions → FFCrate

APIs y estándares · Necesidad de añadir

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Server Component, use client` | `DOM SSR, Model, hydration` |
| `Server Action, use server, revalidatePath` | Punto final y resultado documentado |

## Porta la función

Separar el flujo RSC, etiquetas de revalidación y mutaciones de la UI. Guardar acciones del servidor al antiguo servidor API . Mover la página a un estado determinista SSR para Wasm .

### El árbol del servidor y la isla del cliente

Transmitir el modelo al público en HTML. Los eventos del cliente pertenecen a Wasm después de la hidratación, código del servidor sigue siendo código del servidor.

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

Compare HTML sin JS a los primeros valores después del lanzamiento de Wasm.

[Referencia del ejemplo](/es/libraries/web/)

### Mutaciones y límites del servidor

Deje autorización y mutación en el servidor, dé al navegador sólo el contrato permitido.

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

Envía la grabación sin una sesión, y luego repite con la actual.

## Comprueba el resultado

Compruebe la cookie de identidad, CSRF, el estado de acción fallido y HTML/client en la misma entrada.

## Qué admite FFCrate

FFCrate SSR proporciona HTML y no entiende React Flight, Server Actions cable protocolo, o ISR.

[Documentación de FFCrate](/es/guides/web/) · [Fuente primaria](https://nextjs.org/docs/app/getting-started/server-and-client-components)
