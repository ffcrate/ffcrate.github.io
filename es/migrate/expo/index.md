# Expo → FFCrate

Mantén los nombres de las rutas y comprueba qué capacidad y permiso requiere cada módulo Expo.

## Migration examples

- [Choose and preview a photo](/es/migrate/expo/pick-photo/index.md)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `app/[id].tsx, Stack, useLocalSearchParams` | `file_routes!, LayoutMatch, NavigationStack` |
| `View, Text` | `View, Node, Scope` |
| `app.json, plugins, usePermissions` | `BuildProperties, Request::capabilities, PermissionStatus` |
| `CameraView, onBarcodeScanned` | `Camera::open, scan, close` |
| `expo-file-system, expo-sqlite, SecureStore` | `ffcrate-files, ffcrate-db, ffcrate-secrets` |
| `TaskManager, BackgroundTask` | `Worklet, native scheduler` |
| `eas.json build profile, EAS Submit` | `Cargo, BuildProperties, ffcrate-pack` |
| `EAS Update, runtimeVersion` | `ffcrate-ota, signed package` |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Rutas por archivos, parámetros y diseños

Read the matched id from your route table. Both pages format positive decimal IDs in JavaScript's safe integer range.

```tsx
import { useLocalSearchParams } from "expo-router";
import { Text } from "react-native";

export default function OrderPage() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const number = Number(id);
  const valid = /^\+?\d+$/.test(id) && Number.isSafeInteger(number) && number > 0;
  return <Text>{valid ? "Order " + number : "Order not found"}</Text>;
}
```

`positive_order.rs`

```rust
fn positive_order(id: &str) -> ffcrate::Node {
    let title = id
        .parse::<u64>()
        .ok()
        .filter(|n| (1..=9_007_199_254_740_991).contains(n))
        .map_or_else(|| "Order not found".into(), |id| format!("Order {id}"));
    ffcrate::view! { <Text text={title}/> }
}
```

**Verifica los cambios**

Open /orders/42 and an invalid ID. Verify Order 42 and Order not found respectively.

### Trasladar una pantalla

Migra las vistas de React Native y el estado de la pantalla. Conserva su ruta de entrada para poder cambiar una pantalla cada vez.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Verifica los cambios**

Compara el texto, los botones y las acciones disponibles en Android, iOS y la web.

### Permisos y configuración nativa

Enumera las entradas del manifiesto, los derechos y las claves de plist que añade cada complemento. Valídalos en la compilación nativa. Actualiza la interfaz con el estado del permiso devuelto en ejecución.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Verifica los cambios**

Prueba una instalación limpia, la denegación y una operación que el host no admita. Vuelve a solicitar el permiso y comprueba la interfaz.

### Vista previa de cámara y escaneo

Deja que la pantalla gestione la sesión de cámara y conserva la clave de la vista previa. Trata el resultado del escaneo como una acción de pantalla y cierra la sesión al salir.

`camera.rs`

```rust
use ffcrate::{
    media::{Barcode, BarcodeFormat, Camera, Facing},
    system::{Reply, Request},
};

fn open_preview() -> Request {
    Camera(101).open(201, Facing::Back)
}

fn scan_once() -> Request {
    Camera(101).scan(202, &[BarcodeFormat::Qr])
}

fn read_scan(reply: &Reply) -> Option<String> {
    Barcode::from_reply(reply)?
        .into_iter()
        .next()
        .map(|code| code.value)
}

fn leave_screen() -> Request {
    Camera(101).close(203)
}
```

**Verifica los cambios**

Escanea un código QR. Sal antes de que termine el segundo escaneo y comprueba que se libere la cámara.

### Archivos, SQLite y almacenamiento seguro

Planifica por separado la migración de archivos, registros SQLite y secretos. Comprueba las versiones del esquema y prueba la importación antes de cambiar de almacenamiento.

`sql.rs`

```rust
#[cfg(feature = "db")]
use ffcrate::db::{
    Connection, Error, Migration,
    query::{Column, Table},
};

#[cfg(feature = "db")]
const ORDERS: Table = Table::new("orders");
#[cfg(feature = "db")]
const ID: Column<i64> = ORDERS.column("id");
#[cfg(feature = "db")]
const TITLE: Column<String> = ORDERS.column("title");

#[cfg(feature = "db")]
fn import_order(db: &mut Connection, id: i64, title: &str) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL);",
    }])?;
    let update = ORDERS.update(ID.eq(id), [TITLE.set(title)]);
    let insert = ORDERS.insert([ID.set(id), TITLE.set(title)]);
    db.transaction(|db| {
        if db.apply(&update)? == 0 {
            db.apply(&insert)?;
        }
        Ok(())
    })
}

#[cfg(feature = "db")]
fn lookup(db: &mut Connection, id: i64) -> Result<Option<String>, Error> {
    let order_title = ORDERS.query().filter(ID.eq(id)).select(TITLE);
    Ok(db.fetch(&order_title)?.into_iter().next())
}
```

**Verifica los cambios**

Importa dos veces una copia de los datos de la versión anterior. Compara los ID de los registros y comprueba que el segundo intento no genere duplicados.

### Trabajo en segundo plano y suspensión

Usa `Worklet` para trabajo dentro de una aplicación en ejecución. Para continuar tras una suspensión, usa un planificador del sistema o una API de transferencia compatible y guarda el estado de la tarea.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**Verifica los cambios**

Cancela una tarea con la aplicación activa. En cada sistema compatible, manda la aplicación a segundo plano y comprueba si se reanuda la operación que gestiona el sistema.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Perfiles de compilación e instaladores

Asocia cada perfil con la plataforma, la identidad de firma y el contenido del paquete. Compila con Cargo y deja el empaquetado de escritorio o el envío a la tienda como pasos separados.

`pack.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Text text={name} bold={true}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
            <Button key={change} action={change} label="Next format"/>
        </Column>
    }
}
```

**Verifica los cambios**

Instala el paquete sin conexión con la red desactivada. Inicia la aplicación y comprueba la versión elegida.

[Referencia del ejemplo](/es/libraries/pack/)

### Canales de actualización y firma

Publica paquetes firmados para macOS y Windows y configura los servidores espejo del canal. Distribuye el código ejecutable móvil por el canal de la plataforma.

`ota.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let check = on_press(|e| checked.update(e, |value| !value));
    let mirrors = [
        ("Primary", None),
        ("Mirror 1", Some([1, 3, 0])),
        ("Mirror 2", Some([1, 10, 0])),
    ];
    let installed = [1, 2, 0];
    let result = mirrors
        .iter()
        .filter_map(|(name, version)| version.filter(|v| *v > installed).map(|v| (name, v)))
        .max_by_key(|(_, version)| *version);
    let status = match result {
        Some((mirror, [major, minor, patch])) if *checked.get() => {
            format!("{major}.{minor}.{patch} · {mirror}")
        }
        _ => String::from("Installed 1.2.0"),
    };

    view! {
        <Column gap={8.0}>
            <Text text={status} color_role={ColorRole::Positive}/>
            <Text wrap={true} text="Primary source unavailable · two mirrors"/>
            <Button key={check} action={check} label="Compare versions"/>
        </Column>
    }
}
```

**Verifica los cambios**

Desconecta un servidor espejo, prueba un paquete con firma incorrecta e interrumpe una instalación. Comprueba que la aplicación siga arrancando.

[Referencia del ejemplo](/es/libraries/ota/)

53,983 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/expo/expo)

## Comparación con FFCrate

### Rutas

#### `Expo`

Expo Router construye páginas y navegación desde archivos, soporta enlaces profundos y una ruta compartida para los anfitriones móviles y web.

[Documentación del proyecto](https://docs.expo.dev/router/introduction/)

#### FFCrate

FFCrate vincula la ruta del archivo a tipos Rust y almacena el estado en una instancia de pantalla. Una ruta se puede abrir en Storybook para diferentes anfitriones.

[Documentación de FFCrate](/es/libraries/routing/)

### Entrega de escritorio

#### `Expo`

EAS Build crea binarios de aplicación. EAS Update distribuye JavaScript y recursos a versiones con un entorno de ejecución compatible.

[Documentación del proyecto](https://docs.expo.dev/eas-update/introduction/)

#### FFCrate

En macOS y Windows, el OTA de FFCrate descarga y verifica el paquete firmado completo. Elige un formato portátil, en línea o sin conexión.

[Documentación de FFCrate](/es/libraries/ota/)

### Módulos de sistema operativo

#### `Expo`

Los módulos Expo ofrecen API de JavaScript para dispositivos, resoluciones y medios de comunicación.

[Documentación del proyecto](https://docs.expo.dev/versions/latest/)

#### FFCrate

FFCrate proporciona Rust -métodos y respuestas tipodas de anfitriones nativos. BuildProperties comprueba las entradas en manifiestos, y el objetivo Web puede seleccionar las capacidades del navegador disponibles.

[Documentación de FFCrate](/es/api/#ffcrate-build-properties)

## Anota el comportamiento original

Tome una lista de módulos de expo*, app.config, plugins de configuración, dominios asociados y perfiles de EAS. Anote separadamente lo que realmente funciona sólo en la construcción de desarrollo.

## Porta la vista

Mover un diseño de Expo Router y pantalla a las rutas de archivos, NavigationStack y Scene. Al correr cerca, el antiguo esquema de apertura de enlaces debe servir al anfitrión actual.

## Datos y anfitrión

Distribuir permisos y construir claves en BuildProperties y manifiestos de plataforma. Módulos de Match Expo API a un contrato tipo y host del sistema. Reemplazar las tareas de EAS con sus pasos de CI.

## Compara las dos versiones

Recopilar artefactos de prueba firmados, comprobar la actualización con datos existentes, el enlace profundo después del inicio frío y el escenario de denegación de permisos.

[Documentación del proyecto](https://docs.expo.dev/versions/latest/)

## Bibliotecas y herramientas

- [React Native Reanimated](/es/migrate/expo/reanimated/index.md)
- [FlashList](/es/migrate/expo/flashlist/index.md)
- [React Native Gesture Handler](/es/migrate/expo/gesture-handler/index.md)
- [Expo FileSystem](/es/migrate/expo/expo-file-system/index.md)
- [Expo SecureStore](/es/migrate/expo/expo-secure-store/index.md)
- [Expo Router](/es/migrate/expo/expo-router/index.md)
- [Notificaciones de la exposición](/es/migrate/expo/expo-notifications/index.md)
- [Actualizaciones de Expo / Actualización de EAS](/es/migrate/expo/expo-updates/index.md)
- [Expo Image](/es/migrate/expo/expo-image/index.md)
- [Cámara Expo](/es/migrate/expo/expo-camera/index.md)
- [Ubicación de Expo](/es/migrate/expo/expo-location/index.md)
- [Expo SQLite](/es/migrate/expo/expo-sqlite/index.md)
- [Expo TaskManager / AntecedentesTask](/es/migrate/expo/expo-task-manager/index.md)
- [Expo AuthSession](/es/migrate/expo/expo-auth-session/index.md)
- [Expo](/es/migrate/expo/expo-print/index.md)
- [EAS Build / Submit / Workflows](/es/migrate/expo/expo-build/index.md)
- [Expo Audio / Expo Video](/es/migrate/expo/expo-av/index.md)
