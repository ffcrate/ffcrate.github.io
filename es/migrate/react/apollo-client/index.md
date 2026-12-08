# Apollo Client → FFCrate

Biblioteca · Cobertura parcial

19,781 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/apollographql/apollo-client)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `gql, useQuery, errorPolicy` | GrafQL, DTO y Resultado |
| `InMemoryCache, typePolicies, fetchPolicy` | Mesa de la Entidad y suscripción instantánea |

## Porta la función

Guardar las operaciones de GraphQL y los contratos de error. Encontrar tipoPolicies, buscar la policía y los IDs de objetos. Realizar consultas a través de su transporte y entrar en una capa de normalización si el cliente depende de él.

### Operaciones y errores de grafQL

Dejar consultas y variables en el adaptador API, y el cuerpo de GraphQL se trata como datos y errores incluso a 200.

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

Return HTTP 200 con errores, luego datos parciales. Compare la política de visualización.

### Efectivo y normalización

Mantén identificadores estables y reglas de combinación. Implementa la invalidación de caché y las suscripciones GraphQL en tu adaptador.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Verifica los cambios**

Actualizar la entidad encontrada en la tarjeta y dos listas.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Verifique las entidades de referencia, paginación, invalidación de caché y errores de GraphQL en HTTP 200.

## Qué admite FFCrate

La función ffcrate-network GraphQL verifica la disponibilidad del punto final. No proporciona clientes, cachés o suscripciones similares a Apolo.

[Documentación de FFCrate](/es/api/#ffcrate-network) · [Fuente primaria](https://www.apollographql.com/docs/react/caching/overview)
