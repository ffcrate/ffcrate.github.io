# Alamofire → FFCrate

Biblioteca · Necesita un adaptador

42,396 estrellas GitHub al 2026-12-04. [Fuente del indicador](https://github.com/Alamofire/Alamofire)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `AF.request, validate, responseDecodable` | HTTP port and status verification |
| `RequestInterceptor, RetryPolicy, cancel` | política explícita de repetición e identificación |

## Porta la función

Mover los constructores de solicitudes, validación de respuesta, reingreso y adaptador de token a la interfaz de servicio HTTP. Para descargas verificables, utilice ffcrate-transfer, vinculando la cancelación al propietario.

### Solicitudes, validación y decodificación

Identifica la forma en que codifica parámetros, encabezados, JSON DTO y comportamiento de estado. Para el transporte de Apple almacenado, haga un adaptador estrecho.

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

Compruebe 201, 401 y el cuerpo batido.

### Interceptor, adaptador y cancelación

Cancele la solicitud y proteja el modelo de un evento tardío se revisan por separado.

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

Abre otro orden en el momento de actualizar el token.

## Comprueba el resultado

Echa un vistazo a los códigos 401/429, dos operaciones de refresco paralelas, progreso y retrocesos obsoletos.

## Qué admite FFCrate

Las solicitudes de interceptor y serialización siguen siendo la aplicación API o Apple Bundle.

[Documentación de FFCrate](/es/api/#ffcrate-http) · [Fuente primaria](https://alamofire.github.io/Alamofire/)
