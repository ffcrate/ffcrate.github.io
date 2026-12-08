# The Composable Architecture → FFCrate

Library · Partial coverage

15,047 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/pointfreeco/swift-composable-architecture)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Reducer, StoreOf, Action` | Typed model and pure reduce |
| `@Dependency, TestStore, Effect.cancel` | Services and Controlled Teams |

## Port the feature

Match Reducer, Action and State with the typed update. For scoped stores, define the transmission of events from the child scene, make the effects explicit cancellation commands by ID.

### State, Action and Reducer

Save the enum of actions and decompose the state areas. Output Effects in the application commands.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Check your changes**

Run one sequence of actions in two implementations.

### Dependencies, Test Store and Cancellation

Replace the external source with a test implementation. For reversible effects, set the ID and rule when deinitializing the daughter area.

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

Check the condition after cancellation and re-start.

[Example reference](/libraries/hooks/#api)

## Verify the result

Replay the original TestStore trace, cancellation by ID and conflict of two answers.

## What FFCrate supports

TCA dependency overrides and macro observation must be matched to Services and images.

[FFCrate documentation](/libraries/core/) · [Primary source](https://github.com/pointfreeco/swift-composable-architecture)
