# AFNetworking → FFCrate

Biblioteca · Necesita un adaptador

33,311 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/AFNetworking/AFNetworking)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `AFHTTPSessionManager, AFJSONResponseSerializer` | puerto HTTP y resultado parse |
| `downloadTask, NSProgress, cancel` | FFCrate Transferencia, Estadificación, Identidad |

## Porta la función

Guardar contratos de NSURLSession y la serialización de respuesta mientras mueve la pantalla, tomar tiempo fuera, repetir y errores al servicio, conectar ffcrate-transfer para grandes descargas.

### Administrador de sesión y serialización

Mover bases y reglas de serialización, compartir estados y errores en las funciones Rust del cliente.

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

Compare 200, 404 e incompatible Tipo de contenido.

### Cancelar, Progreso y Archivos

Mantenga el progreso separado del camino final. Compruebe los datos antes de publicar, estadificación clara de su política cuando se canceló.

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

Cancelar la descarga al 50% y comprobar que el archivo antiguo está intacto.

## Comprueba el resultado

Compare cancelar una solicitud cuando el controlador está cerrado y reiniciarlo con un archivo parcialmente descargado.

## Qué admite FFCrate

El proyecto está archivado. Al migrar la lógica del transporte, concéntrese en la unión del sistema soportado.

[Documentación de FFCrate](/es/api/#ffcrate-http) · [Fuente primaria](https://github.com/AFNetworking/AFNetworking)
