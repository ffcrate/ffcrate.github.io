# React Native Worklets → FFCrate

Library · Partial coverage

14,081,926 npm · react-native-worklets downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/react-native-worklets)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `createWorkletRuntime, scheduleOnRuntime` | Registered Program and Worklet |
| `scheduleOnRN, runtime lifecycle` | on_worklet and ID operations |

## Port the feature

Rewrite the worklet body to a deterministic function with stream-owned data. Pass the copied messages and separately define the cancellation, closure, and termination event.

### Features, worker and payload

Rewrite the computation as a function over the transferred values. The program identifier is specified in the host registration.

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

Run from two copies and check that the events correspond to the desired key.

[Example reference](/libraries/hooks/#api)

### Completion, progress and cancellation

Process progress/success/failed/cancelled. Once the screen is closed, reject the late launch ID responses.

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

Create a second run and deliver the first result last.

## Verify the result

Cancel the long task, close the screen before the answer, and check that the next run uses a new identifier.

## What FFCrate supports

The stream set and shared values depend on the host.JS code and captured objects are not imported.

[FFCrate documentation](/libraries/worklets/) · [Primary source](https://docs.swmansion.com/react-native-worklets/)
