# React → FFCrate

Port one JSX screen and keep its state and navigation behavior visible in tests.

## Migration examples

- [Build a searchable product list](/migrate/react/product-filter/index.md)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `JSX, props, children` | `view!, Node` |
| `className, CSS, flex, grid` | `View, classes!, ColorRole` |
| `useState, setState` | `Scope::use_state, State::update` |
| `useReducer, dispatch` | `Scene::update` |
| `useMemo, selectors` | `use_derived, use_memo` |
| `useEffect, useLayoutEffect` | `Scope::use_effect, WindowCommand` |
| `useRef, forwardRef, useImperativeHandle` | `use_ref, ElementRef, ImperativeRef` |
| `createContext, useSyncExternalStore` | `Context<T>, StoreSignal` |
| `map, key` | `Node::children, Scope::child, GlobalId` |
| `value, onChange, onSubmit` | `Field, ActionKind::Change` |
| `React Router, Outlet, navigate` | `file_routes!, recognize, NavigationStack` |
| `Suspense, lazy, Error Boundary` | `Suspense in view!, Resource, Result` |
| `createPortal, Dialog` | `Portal, Layer, Dialog, GlobalId` |

## Port the feature

Move one screen to the same input data.

### Component props and children

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```tsx
export function OrderRow({ title, urgent }: { title: string; urgent: boolean }) {
  return (
    <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
      <span>{title}</span>
      {urgent && <span>Urgent</span>}
    </div>
  );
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

### From CSS to views and classes

Set flex or grid on the view. Move conditional styles into props or utility classes. Express any selector behavior the screen relies on explicitly.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Check your changes**

Narrow the window. Check text wrapping and the appearance of focused and disabled controls.

[Example reference](/libraries/layout/)

### State updates

Start at zero and render the count in the button. Update from the latest count on each press.

```tsx
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(n => n + 1)}>Count {count}</button>;
}
```

`click_count.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count + 1));
    view! { <Button action={add} label={format!("Count {}", count.get())}/> }
}
```

**Check your changes**

Press twice quickly and verify Count 2.

### Actions and reducers

Map events to typed actions. Keep the state transition in `Scene::update` or call a pure reducer from there.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**Check your changes**

Replay Add, Reset and an unrelated action against the same starting state.

### Derived values and memoization

Calculate cheap derived values as you build the node. Cache expensive calculations with `use_memo` and include every changing input in its dependencies.

`use_memo.rs`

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

**Check your changes**

Change the records while keeping the search query. The filtered list should reflect the new records.

[Example reference](/libraries/hooks/#api)

### Effects and cleanup

Run click-triggered requests in the event handler. Set up subscriptions in `use_effect` and return a cleanup function. Measure host layout with a host API.

`use_effect.rs`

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

**Check your changes**

Open, close and reopen the editor. It should focus after mount and leave no duplicate subscriptions. SSR should send no focus command.

[Example reference](/libraries/hooks/#api)

### Refs and child commands

Use `use_ref` for a mutable value and `ElementRef` for a mounted field. Expose a child's operations through `ImperativeRef`.

`imperative.rs`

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

**Check your changes**

Call the focus command before and after the child mounts. Remove the child and check that its handle clears.

[Example reference](/libraries/hooks/#api)

### Context and external stores

Use `Context<T>` for a value shared by descendants. For a changing external store, supply a subscription, a cleanup and client and server snapshots.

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

Change the store from outside the component. The component should show the new value and keep its local state.

[Example reference](/libraries/hooks/#api)

### Conditional children and list keys

Build optional nodes and lists in Rust. Key each row and its component scope with the record ID. Use `GlobalId` when moving mounted content between parents in one window.

**Check your changes**

Reorder the rows. The draft and focus should follow the record they belong to.

### Controlled fields and validation

Keep the typed text as a draft. Parse a separate value from it and validate before saving. Keep the validation in the submit handler even if the button is disabled for invalid input.

```tsx
import { useState } from "react";

export function Amount() {
  const [draft, setDraft] = useState("");
  const [saved, setSaved] = useState(0);
  const amount = Number(draft);
  const valid = /^\+?\d+$/.test(draft.trim()) && amount > 0 && amount <= 4_294_967_295;
  return (
    <form onSubmit={event => {
      event.preventDefault();
      if (valid) setSaved(amount);
    }}>
      <label>Quantity <input value={draft} onChange={event => setDraft(event.target.value)} /></label>
      {!valid && <p>Enter a positive integer</p>}
      <button disabled={!valid}>Save</button>
      <p>Saved {saved}</p>
    </form>
  );
}
```

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Check your changes**

Try an empty field, zero, a letter and 18. Only 18 should be saved.

### URLs, layouts and history

Keep public URLs and parse their parameters when matching the route. Build the route table from files. Keep each visit's draft in its own stack entry and run access checks before opening the screen.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**Check your changes**

Open `/orders/1042/` directly. Try `/orders/bad/` and check the invalid ID screen. Go back and confirm that the previous draft remains.

### Loading, errors and SSR

Put the loading view in the Suspense fallback and read the resource in its child. Render request errors from the result. Handle lazy code loading separately from data loading.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**Check your changes**

Try a delayed response, a success and an error. Read the initial server HTML and compare it with the UI after hydration.

### Portals and dialogs

Define the layer and where focus returns when it closes. Keep the same `GlobalId` if the editor moves between a row and a dialog in one window.

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**Check your changes**

Type in the editor, move it into the dialog and close the dialog. Check the draft and the focus.

[Example reference](/libraries/layers/)

252,721 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/react/react)

## Comparison with FFCrate

### Components and target platforms

#### `React`

React describes components in JavaScript and TypeScript. React DOM links the tree to the browser.

[Project documentation](https://react.dev/learn)

#### FFCrate

Macros view! collects Node from Rust components. General Scene can be opened in a browser or a native window, saving state types and actions.

[FFCrate documentation](/libraries/core/)

### State and effects

#### `React`

React stores the local state of hooks, and effects binds to commit and unmount.

[Project documentation](https://react.dev/reference/react/useEffect)

#### FFCrate

ComponentScene supports state and effects.Scene allows you to explicitly express the same behavior through update, view and model for deterministic tests.

[FFCrate documentation](/libraries/hooks/)

### HTML and offline

#### `React`

React DOM can render the initial HTML on the server and attach React to that HTML in the browser with hydrateRoot.

[Project documentation](https://react.dev/reference/react-dom/server)

#### FFCrate

FFCrate generates HTML from the Rust scene and connects it to a Wasm session. The Storybook export uses a service worker to reopen public pages offline.

[FFCrate documentation](/guides/web/)

## Record the original behavior

Take one URL with download, form, and backup. Lock HTML before hydration, query options, form values on returns, and unmount requests.

## Port the view

Convert JSX components into functions that use view!. Separate event handling and rendering with Scene::update and Scene::view. Use ComponentScene and hooks with stable keys for local state.

## Data and host

Transfer the reducibles to Rust along with the test data. For DOM integrations, tokens and cache, leave clear boundaries. One route can be switched at the level of an existing server.

## Compare both versions

Compare direct URL, Back, Tab focus, form error, query cancellation, and hydration to the same input.

[React screen migration example](/guides/migrate-react/)

[Project documentation](https://react.dev/learn/add-react-to-an-existing-project)

## Libraries and tools

- [shadcn/ui](/migrate/react/shadcn/index.md)
- [Axios](/migrate/react/axios/index.md)
- [Playwright](/migrate/react/playwright/index.md)
- [Material UI](/migrate/react/mui/index.md)
- [Tailwind CSS](/migrate/react/tailwind/index.md)
- [Storybook](/migrate/react/storybook/index.md)
- [Zustand](/migrate/react/zustand/index.md)
- [React Router](/migrate/react/react-router/index.md)
- [TanStack Query](/migrate/react/tanstack-query/index.md)
- [React Hook Form](/migrate/react/react-hook-form/index.md)
- [Zod](/migrate/react/zod/index.md)
- [Motion](/migrate/react/motion/index.md)
- [GSAP](/migrate/react/gsap/index.md)
- [TanStack Table](/migrate/react/tanstack-table/index.md)
- [Apollo Client](/migrate/react/apollo-client/index.md)
- [Radix Primitives](/migrate/react/radix/index.md)
- [React Testing Library](/migrate/react/react-testing-library/index.md)
- [Redux Toolkit / RTK Query](/migrate/react/redux-toolkit/index.md)
- [TanStack Virtual](/migrate/react/tanstack-virtual/index.md)
