# Swift / SwiftUI → FFCrate

Translate SwiftUI state and bindings for one screen. Keep operating-system services behind explicit adapters.

## Migration examples

- [Filter favorite places](/migrate/swift/favorite-places/index.md)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `View, body, ViewBuilder` | view!, Node, Rust's arguments |
| `@State, @Binding, @Observable` | Scope:::use_state, actions and photos |
| `@Environment, EnvironmentObject` | `Context<T>, Services` |
| `.task(id:), onDisappear, Task` | Worklet, effect with cleaning, result |
| `ForEach(id:), List, LazyVStack` | Stable Node Key, FlashList, VirtualRows |
| `NavigationPath, sheet, navigationDestination` | NavigationStack and Dialog/BottomSheet |
| `UIHostingController, NSHostingView, representable` | Embedded and its own native adapter |
| `@Query, ModelContext, NSManagedObjectContext` | ffcrate-db, SQL, model snapshot |

## Port the feature

Move one screen to the same input data.

### SwiftUI View and ViewBuilder

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```swift
import SwiftUI

struct OrderRow: View {
    let title: String
    let urgent: Bool

    var body: some View {
        HStack {
            Text(title)
            if urgent { Text("Urgent") }
        }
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

### State, Binding and Observation

Make the owner of the variable value explicit. Give the poster the snapshot and the action of the recording instead of Binding, and the large object observed through an external store.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**Check your changes**

The two screens can change their filter independently.

[Example reference](/libraries/hooks/#api)

### Environment and dependency

Separate the display settings from the application services. For nested context, save the nearest provider rule and a backup value.

`context.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

**Check your changes**

Compare external and internal providers when switching shifts.

[Example reference](/libraries/hooks/#api)

### Tasks, Cancellations and MainActor

Make a command with a login ID. Background work sends a owned payload. The scene handler applies only the actual event.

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

Walk away before the task ends and reopen the screen with other inputs.

[Example reference](/libraries/hooks/#api)

### ForEach, List and Identity

Borrow a domain ID. For swipe actions and groups, describe the behavior and focus separately.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Check your changes**

Move the lines, change Dynamic Type, and check the scroll to the original entry.

[Example reference](/components/flash-list/)

### NavigationStack and presentation

Match the NavigationPath values to the stack records, the sheet to the individual layer state. Use verifiable parameters to decode the route.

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

Open the record and sheet, close them in reverse order, check the recovery of the draft.

[Example reference](/libraries/routing/)

### UIKit, AppKit and Host

Identify who is responsible for lifecycle, size and accessibility. In brownfield, handle scene commands in a container and explicitly type border messages.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Check your changes**

Check the insertion, focus and closing of the built-in screen when closing the window.

### SwiftData and Core Data

Export business values and explicit link IDs through a versioned format. For a new scheme, check migration in transactions.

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

Open a copy of the old relationship data and repeat the import.

70,664 GitHub · Swift stars at 2026-12-04. [Source of indicator](https://github.com/swiftlang/swift)

## Comparison with FFCrate

### Common interface for different OSes

#### `Swift / SwiftUI`

SwiftUI describes declarative representations and associates them with an observable model on Apple platforms.

[Project documentation](https://developer.apple.com/documentation/swiftui/)

#### FFCrate

FFCrate allows you to reuse the Rust tree and model on Windows, Android and in the browser, saving Apple system calls in the platform adapter.

[FFCrate documentation](/libraries/core/)

### Transitional status

#### `Swift / SwiftUI`

SwiftUI binds state to representation identity and provides its own navigation stack.

[Project documentation](https://developer.apple.com/documentation/swiftui/navigationstack)

#### FFCrate

In FFCrate, the state of each route visit is a separate stack record, and moving the editor from GlobalId between layers saves a copy of it.

[FFCrate documentation](/libraries/routing/)

## Record the original behavior

Mark State, Binding, Observation, Environment, NavigationStack, and SwiftData. Write down when Task is cancelled, which commands require MainActor, and how the document is stored.

## Port the view

Describe the Node screen and the Scene events. Binding imagine both data and action. Put context or Services::scope at the edge of the nested tree. Keep the UIKit/AppKit binding at the surface owner.

## Data and host

Leave SwiftAPI with entitlement and delegate in Xcode-target, pass across your FFI border values with explicit proficiency. Check availability of APIs according to OS version.

## Compare both versions

On iPhone and macOS, if build is needed on both systems, check VoiceOver, Dynamic Type, keyboard, deep link, and cancellation when you close the window.

[Project documentation](https://developer.apple.com/documentation/swiftui)

## Libraries and tools

- [Alamofire](/migrate/swift/alamofire/index.md)
- [SDWebImage](/migrate/swift/sdwebimage/index.md)
- [Kingfisher](/migrate/swift/kingfisher/index.md)
- [SnapKit](/migrate/swift/snapkit/index.md)
- [The Composable Architecture](/migrate/swift/swift-tca/index.md)
- [Swift Package Manager](/migrate/swift/swift-package-manager/index.md)
- [AppKit](/migrate/swift/appkit/index.md)
- [AVFoundation](/migrate/swift/avfoundation/index.md)
- [Combine](/migrate/swift/combine/index.md)
- [Core Data](/migrate/swift/core-data/index.md)
- [Swift Concurrency](/migrate/swift/swift-concurrency/index.md)
- [Swift Observation](/migrate/swift/swift-observation/index.md)
- [SwiftData](/migrate/swift/swiftdata/index.md)
- [UIKit](/migrate/swift/uikit/index.md)
