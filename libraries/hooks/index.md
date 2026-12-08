# Hooks

Keep component state, run effects, read context and subscribe to external stores inside a scene.

Platforms — macOS · Windows · Web.

`ComponentScene` and `Scope` identify state by window, component key and slot name. `use_memo` computes again when its dependencies change.

Effects run after commit. Supply `use_sync_external_store` with a server snapshot for SSR and a subscribe function for the mounted component.

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate --example counter
```

In the Hooks history you can also check the context, imperative links and external storage.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let items = use_state(|| 120_u32);
    let add = on_press(|e| items.update(e, |n| n.saturating_add(40)));
    let total = *items.get();
    let groups = use_memo(total, || total / 40);
    let status = format!("{total} items · {groups} groups");

    view! {
        <Column gap={10.0}>
            <Text text={status}/>
            <Button key={add} action={add} label="Add 40 items"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let items = use_state(|| 120_u32);
    let add = on_press(|e| items.update(e, |n| n.saturating_add(40)));
    let total = *items.get();
    let groups = use_memo(total, || total / 40);
    let status = format!("{total} items · {groups} groups");

    view! { <Button key={add} action={add} label={status}/> }
}
```

## Hook reference

Start with the short forms inside `#[component]`. Bind values and actions with `let name = hook(...)` at the top level. The binding supplies the key. Write `use_effect`, `use_imperative_handle` and `use_debug_value` as top-level statements. Each effect and imperative handle has its own slot at its call site. Use the named `cx` methods in ordinary helpers, for stable item keys in a loop, or when a key must survive a code rename or be shared with another caller. Mount a root component with `ComponentScene::new(1, component)`.

### State and computed values

#### `use_state`

Keep a value such as a counter or a draft for this component instance.

Provide an initializer and read the value with `get`. Use `update` in an event to base the change on the latest stored value.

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

Keep the existing slot key when renaming a binding that already holds state.

```rust
let filter = cx.use_state("query", String::new);
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_state)

#### `use_derived`

Calculate a value for the current render, such as a cart total.

The closure runs every time the component is evaluated. Use it for pure calculations with no cached result.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn total(cx: &mut Scope<'_>) -> Node {
    let quantity = use_state(|| 3_u32);
    let total_cents = use_derived(|| *quantity.get() * 499);
    let total = format!("${}.{:02}", total_cents / 100, total_cents % 100);
    view! { <Text text={total} /> }
}
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_derived)

#### `use_memo`

Reuse a costly result, such as a filtered list, while its inputs stay the same.

Pass every changing input as a dependency. Dependencies are compared with `PartialEq`. For search, include the query and a revision of the records.

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

Give each calculation its own key when a helper caches previews for several records in one scope.

```rust
let preview = cx.use_memo(&format!("preview-{id}"), revision, build_preview);
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_memo)

### Effects and debugging

#### `use_effect`

Set up an external subscription or send a window command when the component mounts.

Setup runs after commit and again when dependencies change. Pass `()` to tie it to the mount. Return a cleanup closure to release the subscription before setup runs again and when the component unmounts. SSR skips setup.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

Use an explicit key when an ordinary helper owns an effect. Give repeated calls from that helper distinct keys so each setup has its own cleanup.

```rust
cx.use_effect("focus-draft", (), move |commands| {
    field.focus(commands);
    None
});
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_effect)

#### `use_debug_value`

Show a value such as a connection state in the component inspector.

Pass a closure that formats the value. Only a debug build calls the formatter.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn filter(cx: &mut Scope<'_>) -> Node {
    let active = use_state(|| false);
    let toggle = on_press(|event| {
        active.update(event, |previous| !previous);
    });
    let status = if *active.get() { "Open only" } else { "All" };
    use_debug_value(|| status.to_owned());
    view! { <Button action={toggle} label={status} /> }
}
```

Supply a label when several debug values need distinct names in the inspector.

```rust
cx.use_debug_value("Task filter", || status.to_owned());
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_debug_value)

### Value and element refs

#### `use_ref`

Keep mutable data that the view does not display, such as a request token.

The same component and slot return the same `Rc<RefCell<T>>`. Writing through the ref schedules no render. Drop the borrow before the next event.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn submit(cx: &mut Scope<'_>) -> Node {
    let attempts = use_ref(|| 0_u32);
    let action = on_press(|_| {
        let previous = *attempts.borrow();
        *attempts.borrow_mut() = previous.saturating_add(1);
    });
    view! { <Button action={action} label="Submit" /> }
}
```

Give each row an explicit key when an ordinary helper keeps a separate ref per row.

```rust
let attempts = cx.use_ref(&format!("attempts-{row_id}"), || 0_u32);
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_ref)

#### `use_element_ref`

Focus an input or select part of its text from another control.

Attach the ref with the JSX `reference` prop. Send a command from a handler or from an effect after commit. The referenced node must support the action and be mounted in the same window.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

Use a stable item key when a loop creates a focus target for each row in the same scope.

```rust
let field = cx.use_element_ref(&format!("order-code-{row_id}"));
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_element_ref)

#### `use_imperative_ref`

Create a typed reference in the parent for commands a child exposes.

Pass the reference to the child. `current()` returns `None` before the child publishes its handle and after it unmounts.

```rust
use ffcrate::{
    Node, component,
    hooks::{ElementRef, ImperativeRef, Scope},
    view,
};

struct EditorCommands {
    input: ElementRef,
}

#[component]
fn editor(cx: &mut Scope<'_>, output: &ImperativeRef<EditorCommands>) -> Node {
    let input = use_element_ref();
    use_imperative_handle(output, input, move || EditorCommands { input });
    view! { <Input reference={input} placeholder="Order" /> }
}

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let editor_ref = use_imperative_ref::<EditorCommands>();
    let focus = on_press(|event| {
        if let Some(editor) = editor_ref.current() {
            editor.input.focus(event.commands);
        }
    });
    let field = cx.child("editor", |cx| editor(cx, &editor_ref));
    view! {
        <View class="gap-2">
            {field}
            <Button action={focus} label="Focus editor" />
        </View>
    }
}
```

Name the reference when a parent helper creates handles for several child instances in one scope.

```rust
let editor_ref = cx.use_imperative_ref::<EditorCommands>(&format!("editor-{row_id}"));
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_imperative_ref)

#### `use_imperative_handle`

Expose specific operations from a child, such as focusing its editor.

The child creates the handle after commit. Changing a dependency replaces the old handle. Unmounting clears it.

```rust
use ffcrate::{
    Node, component,
    hooks::{ElementRef, ImperativeRef, Scope},
    view,
};

struct EditorCommands {
    input: ElementRef,
}

#[component]
fn editor(cx: &mut Scope<'_>, output: &ImperativeRef<EditorCommands>) -> Node {
    let input = use_element_ref();
    use_imperative_handle(output, input, move || EditorCommands { input });
    view! { <Input reference={input} placeholder="Order" /> }
}

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let editor_ref = use_imperative_ref::<EditorCommands>();
    let focus = on_press(|event| {
        if let Some(editor) = editor_ref.current() {
            editor.input.focus(event.commands);
        }
    });
    let field = cx.child("editor", |cx| editor(cx, &editor_ref));
    view! {
        <View class="gap-2">
            {field}
            <Button action={focus} label="Focus editor" />
        </View>
    }
}
```

Use an explicit publication key when creating the handle in a helper without `#[component]`.

```rust
cx.use_imperative_handle("editor-commands", output, input, move || EditorCommands { input });
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_imperative_handle)

### Events

#### `on_press`

Handle a button or pressable activation.

Pass the returned ID as the control's `action`. During dispatch, the handler receives a `HookEvent` with the action, model and host commands.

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

Keep a known action key when another caller already uses it to address this handler.

```rust
let add = cx.on_press("increment", |event| count.update(event, |n| n.saturating_add(1)));
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_press)

#### `on`

Handle a specific event kind, such as changes from an input.

Pass the returned ID as the control's `action`. The handler runs when the ID and `ActionKind` match.

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

Use the same explicit action key when one control sends several event kinds to different handlers.

```rust
let edit = cx.on("search", ActionKind::Change, update_query);
cx.on("search", ActionKind::Submit, submit_query);
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on)

### Context, services and stores

#### `use_context`

Read a shared value such as screen settings inside a subtree.

`Context<T>` defines the name, type and default value. The closest provider supplies the value for its descendants.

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

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_context)

#### `provide_context`

Set a context value for a screen or a smaller subtree.

Build the children inside the provider closure. Use the same nesting when dispatching events so handlers see the same context.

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

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.provide_context)

#### `use_service`

Resolve a dependency by type, such as the data source for a screen.

The nearest override takes precedence over the app binding. Handle `MissingService` at the screen boundary so the user can see what failed.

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

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_service)

#### `provide_services`

Supply a local implementation, such as a fake data source to a screen under test.

Register the override with `Services::insert` and build descendants inside the service scope. Other bindings still resolve from the parent scope.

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

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.provide_services)

#### `use_sync_external_store`

Keep a component in sync with a store that can change outside the scene.

Provide the store identity, a cancellable subscription and functions that read its client and server snapshots. Call `StoreSignal::notify` after a write. Hydration uses the server snapshot for its initial render.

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

Use a slot key for each subscription created from a helper. Use the separate store identity to replace the subscription when its source changes.

```rust
let revision = cx.use_sync_external_store(
    "orders-feed", store_id, subscribe, snapshot, server_snapshot,
);
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_sync_external_store)

### Window measurements

#### `use_safe_area`

Read the remaining insets around content, such as the space reserved around a phone's notch. Enable the `safe-area` feature.

Before the first measurement the value can be `None`. Apply the remaining insets once. The host measures keyboard overlap separately.

```rust
#[cfg(feature = "safe-area")]
fn inset_panel(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let insets = cx
        .use_safe_area()
        .unwrap_or(ffcrate::SafeArea::ZERO)
        .insets();
    let padding = ffcrate::Edges {
        top: insets.top() + 12.0,
        bottom: insets.bottom() + 12.0,
        left: insets.left() + 12.0,
        right: insets.right() + 12.0,
    };
    ffcrate::view! {
        <View class="bg-canvas" padding_edges={padding}>
            <Heading level={1} text="Orders" />
        </View>
    }
}
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_safe_area)

#### `use_dimensions`

Choose a layout from the measured window size, such as a compact layout below 700 px.

Use `content()` for the area available to the scene and `window()` for the whole window. The `viewport` feature includes the dimensions and orientation APIs.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn window_size(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let width = cx
        .use_dimensions()
        .map_or(0.0, |size| size.content().width());
    let status = if width >= 700.0 { "Wide" } else { "Compact" };
    ffcrate::view! { <Text text={status} /> }
}
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_dimensions)

#### `use_orientation`

Read the orientation of the interface and the physical device.

A rotation lock can keep `screen` in portrait while `device` is in landscape. Handle `None` before the first measurement.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn orientation_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = cx.use_orientation().map_or_else(
        || "Orientation unavailable".into(),
        |value| format!("Screen {:?}", value.screen),
    );
    ffcrate::view! { <Text text={status} /> }
}
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_orientation)

#### `use_viewport`

Read window dimensions, orientation and safe insets from one host measurement.

Use the snapshot when layout depends on several values during rotation. `snapshot.safe_area()` reads the insets from that same revision.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_viewport)

### Background tasks

#### `use_worklet`

Bind a component to a named background program registered with the host.

The hook returns a handle for the program. In an event handler, call `spawn` to create a worker and `run` to submit work. [Register the background program](/libraries/worklets/) before running the example.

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

Pass a descriptive thread name to identify the worker in diagnostics or keep its lane ID independent of the local variable name.

```rust
let worker = cx.use_worklet("Order export", PROGRAM);
```

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_worklet)

#### `on_worklet`

Update the view when a worker reports progress, completion or failure.

Read the status from `event.action.kind` and the payload from `event.action.value`. Handle cancellation and failure. If tasks overlap, include a job ID in their messages.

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

[Signature in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_worklet)

## Limitations

- Effects require a host that causes commit. When rendering the server HTML side effects are not launched.
