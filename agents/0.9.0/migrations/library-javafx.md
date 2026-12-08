# JavaFX / OpenJFX → FFCrate

UI-tulkit · Partial coating

3,315 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/openjdk/jfx)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `FXMLLoader, @FXML, ObservableValue` | `View, Node, Scope` |
| `Platform.runLater, Task, Service` | Worklet, Action and Progress |

## Port the feature

Turn an FXML controller into Scene, properties/bindings into computable values and events, ObservableList into keyed rows. Select JavaFX CSS and scene transitions.

### FXML, binding and control

Extract the state from the FXML controller. Mandatory properties and child content are transmitted to the screen function.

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

Check the mode without a child element and the completed version.

### UI Flow and Asynchronous Task

The calculation is off-stage. The progress and the result are applied to the UI processor, the cancellation belongs to the instance of the operation.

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

Check the entry during severe surgery and the window closing.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check the original focus owner, size calculation, Stage modal, and editing event order.

## What FFCrate supports

FXML bootloader and JavaFX scene graph are not included in FFCrate.

[FFCrate documentation](/libraries/core/) · [Primary source](https://openjfx.io/openjfx-docs/)
