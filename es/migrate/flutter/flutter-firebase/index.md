# FlutterFire / Firebase → FFCrate

SDK · Necesita un adaptador

9,282 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/firebase/flutterfire)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `FirebaseAuth, authStateChanges` | puerto de autorización y imagen externa |
| `FirebaseFirestore, FirebaseStorage, rules` | adaptador de backend o servicio |

## Porta la función

Separar Firebase Auth, Firestore, Storage, Analytics y Messaging. Guardar contratos en Cloud a servicios y adaptadores. Mueva cada subservicio y datos de forma independiente.

### Período de sesiones de entrada y renovación

Guardar el proveedor y el acuerdo de verificación/refresco. El puerto de la UI no cambia la autorización del servicio.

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

Compruebe el token caducado y actualice los dos observadores.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Firestore, Almacenamiento y Backend

Las reglas, transacciones, eventos SDK y protección de datos se guardan como requisitos de prueba separados.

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

Compruebe el fallo de lectura, escriba conflicto y latencia extendida.

## Comprueba el resultado

Verifique el token después de reiniciar, subscribiendo en el fondo, presione permisos y reglas de seguridad en el proyecto de prueba.

## Qué admite FFCrate

No hay SDK dedicada Firebase en el FFCrate, y el soporte para un servicio en particular depende de su interfaz oficial.

[Documentación de FFCrate](/es/api/#ffcrate-auth-session) · [Fuente primaria](https://firebase.google.com/docs/flutter/setup)
