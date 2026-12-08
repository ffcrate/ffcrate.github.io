# Expo TaskManager / BackgroundTask → FFCrate

Library · Partial coverage

3,134,578 npm · expo-task-manager downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-task-manager)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `TaskManager.defineTask, BackgroundTask` | Worklet and host registration |
| `task payload, unregisterTaskAsync` | transaction log |

## Port the feature

Set the types of tasks and log in at the start of the process. Use the OS for periodic work, for download at suspension - OS handoff ffcrate-transfer, for process tasks - worklets.

### Registration and implementation

Calculation within the process register under ID. Periodic wake-up schedules the OS according to limited rules, save it for the platform adapter.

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

Distinguish between process pause, screen closure and application termination.

[Example reference](/libraries/hooks/#api)

### Deferred data and recovery

Write down the version, ID, and checkpoint of the task before transferring to the OS. When restarting, restore only current records.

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

Restart during the operation and make sure there is no double recording.

## Verify the result

Check reboot, cancellation, reboot or restart, background start and debugging on a real device.

## What FFCrate supports

The decision to launch is made by the OS. There is no universal guarantee of interval or operation after forced termination.

[FFCrate documentation](/libraries/worklets/) · [Primary source](https://docs.expo.dev/versions/latest/sdk/background-task/)
