# Kotlin / Android → FFCrate

Porta una pantalla Compose, conserva el estado elevado y comprueba Atrás de Android y el método de entrada.

## Migration examples

- [Count glasses of water](/es/migrate/kotlin/water-counter/index.md)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `@Composable, Modifier, LazyColumn` | Ver, Equipos de Nodo, lista virtual |
| `rememberSaveable, StateFlow, ViewModel` | use_state e imagen externa |
| `LaunchedEffect, CoroutineScope, collectLatest` | use_effect , folleto de trabajo, cancelación |
| `NavController, SavedStateHandle, Intent` | NavigationStack, DeepLinks, modelo de grabación |
| `ActivityResult, AndroidManifest, lifecycle` | `Request, Reply, BuildProperties` |
| `@Dao, RoomDatabase, Migration` | ffcrate-db y SQL tipod |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Composable y Modificadores

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.key

data class Order(val id: Long, val title: String)

@Composable
fun Orders(orders: List<Order>) {
    Column { orders.forEach { order -> key(order.id) { Text(order.title) } } }
}
```

`order_rows.rs`

```rust
use ffcrate::{Node, view};

fn orders(rows: &[(u64, &str)]) -> Node {
    let rows = rows
        .iter()
        .map(|&(id, title)| view! { <Text key={id} text={title}/> });
    view! { <View>{rows}</View> }
}
```

**Verifica los cambios**

Reorder two records with the same title and check that their identities stay distinct.

### Recuerda y ViewModel

Poner un borrador temporal en Scope, recuperar los datos que está pasando por la actividad de recreación de una fuente externa.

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

Activar la pantalla y restaurar Actividad separada del cambio de ruta.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### LanzamientoEfecto y coroutines

Separar el resultado de la operación del ciclo de vida del anfitrión, dejar que el ID de lanzamiento y el mensaje de progreso pertenecen a la zona específica.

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

Camine lejos de la pantalla y asegúrese de que el resultado tardío no reemplaza el nuevo.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### NavHost, Intent and Back

Mueva la configuración y el estado guardado del registro. Android Intent directo al persiguiendo el enlace y la escena actual.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**Verifica los cambios**

Check Back con teclado, salida normal y lanzamiento en frío.

[Referencia del ejemplo](/es/libraries/routing/)

### Permisos y ciclo de vida

Consolidar la operación de manifiesto y anfitrión en un escenario de resolución. Especifique el procesamiento de retorno de aplicaciones y deshabilitados/denegados/no compatibles.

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

En el primer comienzo, rechazar el permiso, luego encenderlo a través de la configuración.

### Versiones de habitación y guardadas

Tome la vieja schema subir y mover las consultas DAO con parámetros. Explicitamente establecer el momento para notificar a los observadores después de la confirmación.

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

Compruebe para actualizar la copia de producción con la versión anterior.

23,598 GitHub · Jetpack Muestras de composición a 2026-12-04. [Fuente del indicador](https://github.com/android/compose-samples)

## Comparación con FFCrate

### Dimensiones, componentes y condición

#### `Kotlin / Android`

Jetpack Compose utiliza datos de estado de aplicación composables, modificadores y Android.

[Documentación del proyecto](https://developer.android.com/compose)

#### FFCrate

FFCrate recoge las funciones View y Node a través de Rust y las aplica al modelo general para Android, iOS, escritorio y Web.

[Documentación de FFCrate](/es/libraries/layout/)

### Problemas sistémicos

#### `Kotlin / Android`

AndroidX WorkManager maneja trabajo retrasado con limitaciones del sistema.

[Documentación del proyecto](https://developer.android.com/develop/background-work/background-tasks/persistent)

#### FFCrate

FFCrate separa el trabajo del proceso de las tareas planificadas del sistema operativo. La escena puede recibir resultados a través de mensajes escritos, manteniendo la ventana separada del administrador de tareas.

[Documentación de FFCrate](/es/libraries/worklets/)

## Anota el comportamiento original

Seleccione Actividad/Fragment con archivo de estado y habitación. Haga clic en la pila de atrás, guardadoEstado de entrada, insets de ventana y acciones de WorkManager.

## Porta la vista

Reemplazar composable o XML con Nodo y ganchos, recuerdeGuardable con una instantánea clara, NavHost con NavigationStack y una ruta tipod. Android Actividad deja ciclo de vida, espalda y permisos.

## Datos y anfitrión

Flow, Room y WorkManager toman pasos independientes a través de eventos tipo, tareas SQLite y OS. Permisos y filtros de intención se mantienen al lado de la unión Android.

## Compara las dos versiones

Revisen las esquinas, comiencen fríos a través de Intent, IME, procesar la muerte, conseguir un trabajo de fondo, y TalkBack en Android.

[Documentación del proyecto](https://developer.android.com/compose)

## Bibliotecas y herramientas

- [Retrofit / OkHtp](/es/migrate/kotlin/retrofit/index.md)
- [Dagger / Hilt](/es/migrate/kotlin/hilt/index.md)
- [Ktor Client](/es/migrate/kotlin/ktor/index.md)
- [Kotlin Coroutines / Flujo](/es/migrate/kotlin/kotlin-flow/index.md)
- [Coil](/es/migrate/kotlin/coil/index.md)
- [AndroidX Media3](/es/migrate/kotlin/media3/index.md)
- [AndroidX Navegación](/es/migrate/kotlin/jetpack-navigation/index.md)
- [AndroidX Paging](/es/migrate/kotlin/android-paging/index.md)
- [Jetpack Compose](/es/migrate/kotlin/jetpack-compose/index.md)
- [13 horas reunión privada Sala 5](/es/migrate/kotlin/room/index.md)
- [WorkManager](/es/migrate/kotlin/workmanager/index.md)
