# WorkManager → FFCrate

Library · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Worker, WorkRequest, Constraints` | Host Planner and Worklet for the Process |
| `enqueueUniqueWork, ExistingWorkPolicy, retry` | Sustainable ID, checkpoint and repeat |

## Port the feature

Emphasize one-off/periodic, uniqueness and constraints. Link work to OS tasks, downloads to ffcrate-transfer, repeat without side effects to a permanent task ID.

### Implementation and planning

Leave the execution with the OS constraints on the supported platform. Transfer the tasks of the active process to the explicitly canceled program.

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

Compare the behavior when the network is disconnected and the process stopped.

[Example reference](/libraries/hooks/#api)

### Unique tasks and repetition

Write down the KEEP/REPLACE policy and the intermediate state. For I/O, save the operation ID when repeated.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Check your changes**

Restart after partial processing and check for idempotence.

## Verify the result

Check the network, battery constraints, delayed start-up and recovery after the death of the process.

## What FFCrate supports

Chains and observable WorkInfo need an application owner and storage.

[FFCrate documentation](/libraries/worklets/) · [Primary source](https://developer.android.com/develop/background-work/background-tasks/persistent)
