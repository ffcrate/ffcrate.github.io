# Axios → FFCrate

Biblioteca · Necesita un adaptador

109,527 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/axios/axios)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `axios.create, baseURL, params, timeout` | Port Http, Solicitud, Respuesta |
| `axios.get<T>, AxiosError, validateStatus` | Resultado:Dto, Error de confianza y verificación explícita de estado |
| `interceptors.request/response, refresh` | Adaptador Htp y servicio tipo |
| `AbortController, signal, CancelToken` | Cancelación del transporte + solicitud de identificación |
| `onDownloadProgress, responseType: blob` | ffcrate-transfer , revisión de estado e integridad |

## Porta la función

Guardar URLs de base, defectos, cancelaciones y adaptadores de respuesta. Separar HTTP basado en el navegador y descargas de archivos, definir DTO y políticas de error por separado de la escena.

### Copia, URL y encabezados

Transfiera la configuración de instancia al adaptador. Anota las reglas de serialización de consultas y la URL base. ffcrate-http proporciona arranque y rango del sistema, un API arbitrario requiere un adaptador de transporte.

**Исходная интеграция**

```typescript
import axios from "axios";

const api = axios.create({
  baseURL: "https://orders.example/api",
  timeout: 8000,
  headers: { Accept: "application/json" },
});

export async function loadOrder(id: number, token: string, signal?: AbortSignal) {
  const { data } = await api.get<{ id: number; title: string }>("/orders/" + id, {
    headers: { Authorization: "Bearer " + token }, signal,
  });
  return data;
}
```

**API FFCrate для переноса**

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

Llena la URL con Unicode y espacio, compara la serialización en el cliente y el servidor de pruebas.

### Estatus y decodificación de HTTP

Compruebe el contrato validateStatus, proporcione DTO después de decodificar bytes. Distinguir entre el fracaso del transporte y el estado HTTP.

**Verifica los cambios**

Espere resultados separados para 200, 404, 422, tiempo de salida y JSON roto.

### Interceptores, Auth y Repetition

Establecer preparación de encabezado antes de enviar, 401 procesamiento después. Actualizar el token hacer en una actualización activa con repetición limitada.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Verifica los cambios**

Entrega dos respuestas 401 a la vez y comprueba una actualización.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Cancelación y respuestas obsoletas

Envíe la señal de cancelación soportada al transporte. Cuando devuelva la respuesta, actualice el modelo sólo para el ID activo, incluyendo la rama de error.

**Исходная интеграция**

```typescript
let current: AbortController | undefined;

export async function openOrder(id: number, token: string) {
  current?.abort();
  const controller = new AbortController();
  current = controller;
  const order = await loadOrder(id, token, controller.signal);
  if (current === controller) showOrder(order);
}
```

**API FFCrate для переноса**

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

Cambia el orden y entrega la respuesta anterior después del nuevo.

### Subir el progreso y la publicación de archivos

Deje que la UI se inscriba para avanzar en la clave de operación. Compruebe el tamaño/hash del archivo escalonado antes de ser reemplazado, y procesar la respuesta parcial por separado.

**Исходная интеграция**

```typescript
const response = await api.get("/orders/1042/report.pdf", {
  responseType: "blob",
  onDownloadProgress: ({ loaded, total }) => renderProgress(loaded, total),
});
await publishReport(response.data);
```

**API FFCrate для переноса**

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

Interrumpe la descarga, restaurar, luego comprobar que el archivo antiguo se lee antes de la publicación exitosa.

## Comprueba el resultado

Compare las solicitudes con cookies y CORS, error de red, abortar y repetir después de 401.

## Qué admite FFCrate

ffcrate-http no tiene un API común para casos de Axios e interceptores.

[Documentación de FFCrate](/es/api/#ffcrate-http) · [Fuente primaria](https://axios-http.com/docs/intro)
