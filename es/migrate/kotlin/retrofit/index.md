# Retrofit / OkHtp → FFCrate

Biblioteca · Necesita un adaptador

43,945 GitHub · estrellas de retrecha en 2026-12-04. [Fuente del indicador](https://github.com/lysine-dev/retrofit)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `@GET, @Path, Converter, OkHttp Interceptor` | puerto HTTP, DTO y cabeceras generales |
| `Call.cancel, enqueue, retryOnConnectionFailure` | adaptador de cancelación y ID de lanzamiento |

## Porta la función

Guardar contratos de método anotados, campos nulos, serialización y códigos de error. Traducir llamadas a la interfaz Rust del repositorio y dejar el transporte al host configurado hasta que se implemente el API.

### Firmas, convertidores e interceptores

Ponga los parámetros de ruta, tipo de respuesta y cabecera en función Rust. Deje los convertidores de procesamiento del cuerpo en la frontera.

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

Compare el parámetro bind, el estado y el error de decodificación.

### Cancelación, repetición y llamada de error

No cambie el comportamiento de las mutaciones durante el tiempo de salida. Cancele la clave activa y vuelva a comprobar la respuesta tardía.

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

Simular el tiempo con repetir Obtener y cancelar antes de la respuesta.

## Comprueba el resultado

Compare la llamada a auth, refrescar token, multiparte, tiempo de respuesta y cancelación cuando navega.

## Qué admite FFCrate

Las API y los interceptores de HTTP no están incluidos todavía en ffcrate-http.

[Documentación de FFCrate](/es/api/#ffcrate-http) · [Fuente primaria](https://github.com/square/retrofit)
