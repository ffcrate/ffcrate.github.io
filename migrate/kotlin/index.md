# Kotlin / Android → FFCrate

Port a Compose screen, keeping hoisted state and checking Android Back and IME behavior.

## Migration examples

- [Count glasses of water](/migrate/kotlin/water-counter/index.md)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `@Composable, Modifier, LazyColumn` | View, Node teams, virtual list |
| `rememberSaveable, StateFlow, ViewModel` | use_state and external image |
| `LaunchedEffect, CoroutineScope, collectLatest` | use_effect, worklet, cancellation |
| `NavController, SavedStateHandle, Intent` | NavigationStack, DeepLinks, recording model |
| `ActivityResult, AndroidManifest, lifecycle` | `Request, Reply, BuildProperties` |
| `@Dao, RoomDatabase, Migration` | ffcrate-db and typed SQL |

## Port the feature

Move one screen to the same input data.

### Composable and Modifiers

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

**Check your changes**

Reorder two records with the same title and check that their identities stay distinct.

### Remember and ViewModel

Put a temporary draft in Scope, recover the data that's going through recreation Activity from an external source.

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

**Check your changes**

Turn the screen and restore Activity separately from the route change.

[Example reference](/libraries/hooks/#api)

### LaunchedEffect and coroutines

Separate the result of the operation from the life cycle of the host, let the launch ID and the progress message belong to the specific area.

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

**Check your changes**

Walk away from the screen and make sure the late result doesn’t replace the new one.

[Example reference](/libraries/hooks/#api)

### NavHost, Intent and Back

Move the settings and the saved state of the record. Android Intent direct to the typed parsing of the link and the current scene.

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

**Check your changes**

Check Back with keyboard, normal output and cold launch.

[Example reference](/libraries/routing/)

### Permits and life cycle

Consolidate manifest and host operation into one resolution scenario. Specify disabled/denied/unsupported and application return processing.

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

**Check your changes**

At the first start, reject the permission, then turn it on through the settings.

### Room and saved versions

Take the old schema upload and move the DAO queries with parameters. Explicitly set the moment to notify observers after commit.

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

**Check your changes**

Check to update the production copy with the previous version.

23,598 GitHub · Jetpack Compose samples at 2026-12-04. [Source of indicator](https://github.com/android/compose-samples)

## Comparison with FFCrate

### Dimensions, components and condition

#### `Kotlin / Android`

Jetpack Compose uses composables, Modifier, and Android application status data.

[Project documentation](https://developer.android.com/compose)

#### FFCrate

FFCrate collects View and Node through Rust features and applies them to the overall model for Android, iOS, desktop and Web.

[FFCrate documentation](/libraries/layout/)

### Systemic challenges

#### `Kotlin / Android`

AndroidX WorkManager handles delayed work with system limitations.

[Project documentation](https://developer.android.com/develop/background-work/background-tasks/persistent)

#### FFCrate

FFCrate separates the work of the process from the planned tasks of the OS. The scene can receive results through typed messages, keeping the window separate from the task manager.

[FFCrate documentation](/libraries/worklets/)

## Record the original behavior

Select Activity/Fragment with state and room file. Click back stack, savedInstanceState, window insets, and WorkManager actions.

## Port the view

Replace composable or XML with Node and hooks, rememberSaveable with a clear snapshot, NavHost with NavigationStack and a typed route. Android Activity leaves lifecycle, back and permissions.

## Data and host

Flow, Room, and WorkManager take independent steps through typed events, SQLite, and OS tasks. Permissions and intent filters are kept next to Android binding.

## Compare both versions

Check corners, cold start through Intent, IME, process death, getting a background job, and TalkBack on Android.

[Project documentation](https://developer.android.com/compose)

## Libraries and tools

- [Retrofit / OkHttp](/migrate/kotlin/retrofit/index.md)
- [Dagger / Hilt](/migrate/kotlin/hilt/index.md)
- [Ktor Client](/migrate/kotlin/ktor/index.md)
- [Kotlin Coroutines / Flow](/migrate/kotlin/kotlin-flow/index.md)
- [Coil](/migrate/kotlin/coil/index.md)
- [AndroidX Media3](/migrate/kotlin/media3/index.md)
- [AndroidX Navigation](/migrate/kotlin/jetpack-navigation/index.md)
- [AndroidX Paging](/migrate/kotlin/android-paging/index.md)
- [Jetpack Compose](/migrate/kotlin/jetpack-compose/index.md)
- [Room](/migrate/kotlin/room/index.md)
- [WorkManager](/migrate/kotlin/workmanager/index.md)
