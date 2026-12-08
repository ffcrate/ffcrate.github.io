# Dio → FFCrate

Biblioteca · Necesita un adaptador

12,844 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/cfug/dio)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Dio, BaseOptions, Interceptors` | HTTP Puerto y Rust Política de Medioware |
| `CancelToken, onReceiveProgress` | Cancelación de eventos de transporte, identificación y progreso |

## Porta la función

Ahorre políticas de autorización, tiempo de salida, reingreso, interceptores y cancelación para aplicaciones HttpClient compartidas. Para archivos más grandes, utilice ffcrate-transfer con verificación SHA-256.

### BaseOptions, Headers and Interceptors

Ponga la URL base y el encabezado auth en el adaptador cliente, procesamiento de estado en Resultado, y confirme el método y el soporte de encabezado para cada host.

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

Compare 2xx, timeout y 401 con transporte fijo.

### CancelToken and Progress

Cancele el IO cuando sea posible.El modelo revisa por separado el ID para que una respuesta tardía no actualice otro orden.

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

Deja de descargar al salir y entregar una respuesta tardía.

## Comprueba el resultado

Ejecute el refresco exactamente una vez, tiempo fuera, repetir la solicitud, cambiar la red y cancelar la transferencia.

## Qué admite FFCrate

El ffcrate-http actual se centra en las descargas HTTPS y el ensayo limitado. No hay completo HTTP API con tubería de interceptor.

[Documentación de FFCrate](/es/api/#ffcrate-http) · [Fuente primaria](https://pub.dev/packages/dio)
