# Swift Concurrency → FFCrate

APIs and Standards Need an Adapter

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Task, TaskGroup, @MainActor` | team and worklet |
| `AsyncStream, withTaskCancellationHandler` | StoreSignal and Operation Generation |

## Port the feature

Match actor isolation and structured cancellation with Rust task owners. Pass owned snapshots. UI mutating portions forward through host events.

### Task, MainActor and cancellation

Separate the computation and the application of the result. In the task, transfer the desired owned data, read the results in the UI area.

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

Cancel the group when you leave and open a new copy.

[Example reference](/libraries/hooks/#api)

### AsyncSequence and Late Results

Organize the flow of images and the rule of termination. Make the cancellation of transport separate from the filtering of late events.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Check your changes**

After cancellation, the response does not change the state of the other screen.

## Verify the result

Check cancellation when closing the parent, concurrent requests and no background updates to the destroyed scene.

## What FFCrate supports

Actors and TaskGroup Swift are not executed in Rust. The semantics of each task is defined by the boundary.

[FFCrate documentation](/libraries/worklets/) · [Primary source](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)
