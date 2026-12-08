# Tauri Shell / sidecars → FFCrate

Library · Needs an adapter

828,634 npm · @tauri-apps/plugin-shell downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-shell)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Command.create, shell permissions` | typed allowlist and payload verification |
| `Child, stdout events, kill` | Limited messages worker and stop |

## Port the feature

Invent commands and lifecycle sidecar. Select worklets for application tasks, leave a separate process with the host with the typed allowlist protocol.

### Commands and verifiable parameters

Allowed operations to be given explicit types and arguments. Leave the execution of the sidecar to the native application adapter.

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

Send an unfamiliar method and a value of the wrong type.

### Withdrawal Flow, Cancellation and Lifetime

Link the process to the operation and the owner. Separately limit the size of the output and the method of completion when you close the window.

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

Close the window during an active process and check for no late update.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check sidecar closure, timeout, re-start, and rejection of unexpected arguments.

## What FFCrate supports

There is no common plugin API commands and sidecar delivery compatible with Tauri in the FFCrate.

[FFCrate documentation](/libraries/worklets/) · [Primary source](https://v2.tauri.app/plugin/shell/)
