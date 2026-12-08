# URLSession → FFCrate

API y estándares · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `URLSession.data(for:), URLRequest` | Puerto HTTP y Resultado |
| `background session, downloadTask, resumeData` | ffcrate-transfer , puesta en escena y revista |

## Porta la función

Guardar la configuración de URLSession, delegada y de fondo ID de sesión como parte del host Apple. Para la aplicación, stream to ffcrate-transfer , dejar las solicitudes de servidor a un adaptador dedicado.

### Tareas, URLSolicitud y HTTP Statuses

Tomar el tiempo y delegar el procesamiento de la UI. Para los métodos generales, ahorrar el transporte nativo detrás del contrato.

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

Compare redirect, 304, y error de red.

### Archivos, ETags y recuperación

Para descargar después de la suspensión, utilice el backend de sistema operativo soportado. Guardar el control antes de transferir la propiedad, publicar el archivo después de comprobar.

`staged_file.rs`

```rust
use std::{fs, io, path::Path};

fn validate_and_publish(
    staged: &Path,
    destination: &Path,
    verify: impl FnOnce(&Path) -> io::Result<()>,
) -> io::Result<()> {
    verify(staged)?;
    fs::File::open(staged)?.sync_all()?;
    fs::rename(staged, destination)
}
```

**Verifica los cambios**

Detenga la aplicación y compruebe el resultado después de su devolución.

## Comprueba el resultado

Comprueba el trabajo post-suspensión, delegue la re-entrega cuando se reinicia, y la reacción al nuevo ETag.

## Qué admite FFCrate

FFCrate cubre el script de descarga. Las cookies HTTP/auth y el delegado de sesión personalizado se almacenan detrás del puente.

[Documentación de FFCrate](/es/api/#ffcrate-transfer) · [Fuente primaria](https://developer.apple.com/documentation/foundation/urlsession)
