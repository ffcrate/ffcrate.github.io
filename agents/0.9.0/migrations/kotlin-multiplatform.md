# Kotlin Multiplatform → FFCrate

Inventory common and platform source sets before moving the shared UI and keeping platform-specific services.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `@Composable, expect/actual` | Node and trait with implementation |
| `stateIn, collectAsState, remember` | `use_sync_external_store, use_state` |
| `commonMain, platform modules, Koin` | `Cargo, Services, trait` |
| `ComponentContext, ChildStack` | NavigationStack and Scope |
| `SQLDelight, Ktor, serialization` | ffcrate-db, HTTP port, DTO |

## Port the feature

Move one screen to the same input data.

### Shared UI and platform adapters

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```kotlin
import androidx.compose.foundation.layout.Row
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

@Composable
fun OrderRow(title: String, urgent: Boolean) {
    Row {
        Text(title)
        if (urgent) Text("Urgent")
    }
}
```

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

**Check your changes**

Toggle the flag and keep the enclosing row identity unchanged.

### StateFlow and snapshot

A snapshot of the source becomes the input of the scene. Save the initial value, conflation, and start rules if the UI depends on them.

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

Update the value before and immediately after mounting and compare the final picture.

[Example reference](/libraries/hooks/#api)

### Modules and regional references

Put a common domain in a Rust library, implementations in hosts, and a service binding in an area should survive as long as a screen or an application.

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

**Check your changes**

Substitute one fixture service and check that the area of the adjacent window has not changed.

[Example reference](/libraries/hooks/#api)

### Decompose and Status of Records

Give each record its own key, record stored values and deflection of outdated events during destruction.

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

Return from the nested route, then restart the host with the restored model.

[Example reference](/libraries/routing/)

### SQL and transport

Save the schema and protocol. Move the SQL settings and HTTP error display explicitly. iOS and Android can use different transport adapters.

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

Check the API contract tests and values after the transaction.

19,513 GitHub · Compose Multiplatform stars at 2026-12-04. [Source of indicator](https://github.com/JetBrains/compose-multiplatform)

## Comparison with FFCrate

### Separation of common and platform

#### `Kotlin Multiplatform`

Kotlin Multiplatform keeps common code in commonMain and platform implementations in separate source sets.

[Project documentation](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html)

#### FFCrate

FFCrate separates the Rust domain model and hosts through Cargo packets. One Scene is assembled in native and Web, and system functions remain in adapters.

[FFCrate documentation](/guides/project-structure/)

### System UI surfaces

#### `Kotlin Multiplatform`

Compose Multiplatform provides a common declarative UI and integration with its platform container.

[Project documentation](https://www.jetbrains.com/compose-multiplatform/)

#### FFCrate

The FFCrate Embedded can be connected to the controlled surface gradually, the owner transmits the input, and the Rust scene retains the identity of the elements and the model.

[FFCrate documentation](/api/#ffcrate-brownfield)

## Record the original behavior

Delete the commonMain/actual matrix and platform dependencies. Find the boundaries of Compose Multiplatform, base, network client, and exportable XCFramework.

## Port the view

Implement one common Rust scene. Link to mobile, desktop and web targets as needed. Check Compose layout rules separately on the browser layout.

## Data and host

Save your existing SQLDelight data and URL. Leave your KMP business logic behind a temporary native interface, or migrate a module with the same contract tests.

## Compare both versions

Run one sample on two mobile hosts, check schema/transaction export and cancellation, and check CORS and direct links on the web.

[Project documentation](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html)

## Libraries and tools

- [Compose Multiplatform](/migrate/kotlin-multiplatform/compose-multiplatform/index.md)
- [Ktor Client](/migrate/kotlin-multiplatform/ktor/index.md)
- [Kotlin Coroutines / Flow](/migrate/kotlin-multiplatform/kotlin-flow/index.md)
- [Coil](/migrate/kotlin-multiplatform/coil/index.md)
- [Koin](/migrate/kotlin-multiplatform/koin/index.md)
- [SQLDelight](/migrate/kotlin-multiplatform/sqldelight/index.md)
- [Decompose](/migrate/kotlin-multiplatform/decompose/index.md)
- [AndroidX Paging](/migrate/kotlin-multiplatform/android-paging/index.md)
