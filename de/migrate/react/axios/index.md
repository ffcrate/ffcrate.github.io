# Axios → FFCrate

Bibliothek · Benötigt einen Adapter

109.527 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/axios/axios)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `axios.create, baseURL, params, timeout` | Port Http, Anfrage, Antwort |
| `axios.get<T>, AxiosError, validateStatus` | Ergebnis<Dto, Fehler> und explizite Statusüberprüfung |
| `interceptors.request/response, refresh` | Http-Adapter und typisierter Dienst |
| `AbortController, signal, CancelToken` | Stornierung des Transports + ID-Antrag |
| `onDownloadProgress, responseType: blob` | ffcrate-transfer, Staging und Integritätsprüfung |

## Funktion portieren

Speichern Sie Basis-URLs, Standardwerte, Stornierungen und Antwortadapter. Separate browserbasierte HTTP- und Datei-Downloads, definieren Sie DTO- und Fehlerrichtlinien getrennt von der Szene.

### Copy, URL und Header

Übertragen Sie die Instanzeinstellungen auf den Adapter. Notieren Sie sich die Abfrage-Serialisierungsregeln und die Basis-URL. ffcrate-http bietet System-Boot und Range, ein beliebiger API benötigt einen Transportadapter.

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

**Änderungen überprüfen**

Füllen Sie die URL mit Unicode und Speicherplatz aus, vergleichen Sie die Serialisierung auf dem Client und dem Testserver.

### HTTP-Status und Decodierung

Überprüfen Sie den validateStatus-Vertrag, geben Sie DTO nach der Dekodierung von Bytes an und unterscheiden Sie zwischen Transportfehler und HTTP-Status.

**Änderungen überprüfen**

Erwarten Sie separate Ergebnisse für 200, 404, 422, Timeout und gebrochene JSON.

### Interceptoren, Auth und Wiederholung

Setzen Sie die Header-Vorbereitung vor dem Senden, 401 Verarbeitung danach. Aktualisieren Sie das Token bei einem aktiven Update mit begrenzter Wiederholung.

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

**Änderungen überprüfen**

Liefern Sie zwei 401 Antworten auf einmal und überprüfen Sie eine Aktualisierung.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Stornierung und veraltete Antworten

Wenn Sie die Antwort zurücksenden, aktualisieren Sie das Modell nur für die aktive ID, einschließlich des Fehlerzweigs.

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

**Änderungen überprüfen**

Ändern Sie die Bestellung und liefern Sie die vorherige Antwort nach der neuen.

### Fortschritt und Dateiveröffentlichung hochladen

Lassen Sie sich von der Benutzeroberfläche für den Fortschritt des Operationsschlüssels anmelden. Überprüfen Sie die Größe/den Hash der gestaffelten Datei, bevor Sie ersetzt werden, und verarbeiten Sie die Teilantwort separat.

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

**Änderungen überprüfen**

Unterbrechen Sie den Download, stellen Sie wieder her und überprüfen Sie dann, ob die alte Datei vor der erfolgreichen Veröffentlichung gelesen wurde.

## Ergebnis prüfen

Vergleichen Sie Anfragen mit Cookies und CORS, Netzwerkfehler, Abbruch und Wiederholung nach 401.

## Was FFCrate unterstützt

ffcrate-http hat keinen gemeinsamen API für Axios-Instanzen und Abfangjäger.

[FFCrate-Dokumentation](/de/api/#ffcrate-http) · [Primärquelle](https://axios-http.com/docs/intro)
