# Riverpod → FFCrate

Library · Partial coverage

7,437 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/rrousselGit/riverpod)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `ProviderScope, ref.watch, overrides` | Services, use_service, subscription |
| `FutureProvider.family, AsyncValue, autoDispose` | Resource<Result>, Key ID and Cancellation |

## Port the feature

Move providers to typed Services and repositories. AsyncValue save as enum states, family as map by parameters, autoDispose as the owner closing the task in cleanup.

### Provider, Scope and override

Transfer the service factories to the root and nested areas. read/watch distinguish by the need to update the view.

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

Replace the API in one area and look at the state of the neighboring one.

[Example reference](/libraries/hooks/#api)

### AsyncValue, families and autoDispose

Move loading/data/error as separate states. The changing parameter creates a new query key; configure cleanup when unmounting.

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

Leave during Future and log in to another instance with a new setting.

## Verify the result

Check override in the test, cancellation on care, snapshots of two settings and update provider on return.

## What FFCrate supports

Provider graph and Riverpod co-generation are not automatically built.

[FFCrate documentation](/libraries/hooks/) · [Primary source](https://riverpod.dev/docs/introduction/getting_started)
