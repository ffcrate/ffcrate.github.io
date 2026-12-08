# SolidJS → FFCrate

Translate signals and their computed values into scene state. Test which updates affect each view.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `createSignal, createMemo` | `use_state, use_memo` |
| `Show, For, Index, props` | view!, Rust match and stable keys |
| `createEffect, onCleanup, createRoot` | Scope: :use_effect and cleanup |
| `createResource, Suspense, ErrorBoundary` | Resource<Result<T, E>>, Suspense в view! |
| `Solid Router, useParams, useNavigate` | `file_routes!, recognize, NavigationStack` |

## Port the feature

Move one screen to the same input data.

### Signals, memo and tracking

Store the search input. Both views filter the same three items using a trimmed, case-insensitive query.

```tsx
import { createMemo, createSignal } from "solid-js";

export function Materials() {
  const [query, setQuery] = createSignal("");
  const items = ["Paper", "Ink", "Cardboard"];
  const matches = createMemo(() =>
    items.filter(item => item.toLowerCase().includes(query().trim().toLowerCase())));
  return <>
    <label>Search materials <input value={query()} onInput={e => setQuery(e.currentTarget.value)} /></label>
    <p>{matches().join(", ")}</p>
  </>;
}
```

`materials.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn materials(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let edit = on(ActionKind::Change, |e| query.set(e, e.action.value.clone()));
    let filter = query.get().trim().to_lowercase();
    let found = ["Paper", "Ink", "Cardboard"]
        .into_iter()
        .filter(|item| item.to_lowercase().contains(&filter))
        .collect::<Vec<_>>()
        .join(", ");
    view! {
        <View>
            <Field action={edit} label="Search materials" value={query.get()}/>
            <Text text={found}/>
        </View>
    }
}
```

**Check your changes**

Type PA, then clear the field. Check the same matching items in both versions.

### Show, For and JSX

Separate the binding to the record from the binding to the index. When sorting, the node goes after the recording, because the key is taken from the model.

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

Check out the sorting with open editing.

### Effects, Root Scale and Cleanup

Make the dependencies explicit, register the effect after commit, and link the lifespan of the resource to the instance.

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

When unmounting and re-entry, the resource is opened exactly once.

[Example reference](/libraries/hooks/#api)

### Resource, Suspense and Errors

Завершайте ресурс через Resolve. Укажите fallback в Suspense и прочитайте результат в дочернем узле.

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

Check the waiting, ready and wrong answer on one page.

### Navigation and parameters

Save each external address and search params values. For the child layout, keep the context area stable.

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

Click on the link, copy the URL and open on a blank tab.

37,084 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/solidjs/solid)

## Comparison with FFCrate

### Subscriptions and calculations

#### `SolidJS`

Solid binds effects to reading signals by tracking updates fine-grained.

[Project documentation](https://docs.solidjs.com/concepts/intro-to-reactivity)

#### FFCrate

FFCrate allows you to type a picture and subscribe to the external state, and keep the calculations in memo. The widget contract remains the same when you move from the DOM to the native host.

[FFCrate documentation](/libraries/hooks/)

### Delayed content

#### `SolidJS`

Solid uses resources and Suspense for asynchronously loaded parts of the tree.

[Project documentation](https://docs.solidjs.com/reference/components/suspense)

#### FFCrate

In FFCrate, Suspense accepts typed Resource and Suspension. You can create and resolve the wait from the usual Rust-logic of the scene.

[FFCrate documentation](/libraries/hooks/)

## Record the original behavior

Separate browser effects and DOM accesses from data.

## Port the view

Implement the components with view!. Place ComponentScene boundaries around independently updated sections and use explicit list keys.

## Data and host

Name the fast-loader states and pass the typed Suspense token.Give the leads a measurement of the number of renders, as the fine-grained strategy is different.

## Compare both versions

Reproduce a quick change in the resource parameter, cancellation, fallback and nested boundaries errors.

[Project documentation](https://docs.solidjs.com/concepts/intro-to-reactivity)

## Libraries and tools

- [Tailwind CSS](/migrate/solidjs/tailwind/index.md)
- [Vite](/migrate/solidjs/vite/index.md)
- [TanStack Query](/migrate/solidjs/tanstack-query/index.md)
- [TanStack Virtual](/migrate/solidjs/tanstack-virtual/index.md)
- [Solid Primitives](/migrate/solidjs/solid-primitives/index.md)
- [Solid Router](/migrate/solidjs/solid-router/index.md)
