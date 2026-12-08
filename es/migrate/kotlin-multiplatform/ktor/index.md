# Ktor Client → FFCrate

Biblioteca · Necesita un adaptador

14,587 GitHub · estrellas Ktor 2026-12-04. [Fuente del indicador](https://github.com/ktorio/ktor)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `HttpClient, defaultRequest, ContentNegotiation` | puerto HTTP y código DTOc |
| `HttpRequestRetry, suspend, cancel` | Solicitud de identificación, procesamiento de reingresos y cancelación |

## Porta la función

Guardar contrato de solicitud/respuesta, motor, ContentNegotiation, auth y cancelación. Para archivos, utilice ffcrate-transfer. Para APIs, porte el adaptador de red bajo contrato o deje Ktor fuera de KMP.

### HtpClient y Plugins

Establece la lógica de Content-Type, cabeceras y timeout con el adaptador. Mueva el codec cliente de solicitudes y respuestas por separado.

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

Echa un vistazo al JSON inválido, 403 y el encabezado instalado.

### Coroutines, retry y cola

Guardar las reglas para repetir por método y razón para el fracaso, especialmente para la grabación. Una respuesta obsoleta no debe reemplazar la vista.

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

Repita el tiempo y compruebe sin doble mutación.

## Comprueba el resultado

Verifique la teleresponsa tipo, CORS, cookies, retry después de 401 y timeout.

## Qué admite FFCrate

No hay un equivalente común de la tubería de plugin y WebSocket API en ffcrate-http .

[Documentación de FFCrate](/es/api/#ffcrate-http) · [Fuente primaria](https://ktor.io/docs/client-create-new-application.html)
