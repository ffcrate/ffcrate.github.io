# iced → FFCrate

Carry over messages and update logic. Replace the widget tree and map tasks and subscriptions to the host.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `application, view, update, Message` | `Scene::view, Scene::update, Action` |
| `Task::perform, Subscription` | Worklet, cleaning effect, StoreSignal |
| `Row, Column, Length::Fill, Theme` | View, Flex, Basis, Roles of Colors |
| `text_input::Id, scrollable::Id` | ElementRef and node commands |

## Port the feature

Move one screen to the same input data.

### Elm view/update and Message

Both reducers receive a typed message and modify the supplied counter.

```rust
enum Message { Add, Reset }

fn update(count: &mut u32, message: Message) {
    match message {
        Message::Add => *count = count.saturating_add(1),
        Message::Reset => *count = 0,
    }
}
```

`counter_reducer.rs`

```rust
enum Message {
    Add,
    Reset,
}

fn update(count: &mut u32, message: Message) {
    *count = match message {
        Message::Add => count.saturating_add(1),
        Message::Reset => 0,
    };
}
```

**Check your changes**

Dispatch Add twice and Reset. Both reducers produce 1, 2 and 0.

### Task and Subscription

A single-result task and a long-term subscription carry over different contracts. Events come to the model through ID and relevance testing.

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

Cancel the computation, compare progress and restart.

[Example reference](/libraries/hooks/#api)

### Widgets, lengths and view settings

Calculate a rule for the allocation of space in each axis, transfer the topic to semantic roles and testable variants.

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

Compare short and long text with the same window size.

[Example reference](/libraries/layout/)

### Focus, scroll and program commands

For the scroll, keep the offset separate from the focus and recover after construction.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Check your changes**

Check the focus shift with the button and return to the list position.

[Example reference](/libraries/hooks/#api)

32,200 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/iced-rs/iced)

## Comparison with FFCrate

### Model of action

#### `iced`

Iced links Message, Update, and View in an Elm-like application cycle.

[Project documentation](https://book.iced.rs/)

#### FFCrate

FFCrate also allows you to leave the update explicit, and build an independent markup from Node. The same model can be fed to the browser SSR without overwriting events.

[FFCrate documentation](/libraries/core/)

### Supply and examples

#### `iced`

Iced runs reusable widgets on desktop and Web with host setup.

[Project documentation](https://book.iced.rs/)

#### FFCrate

FFCrate supplies a catalog of shared stories for desktop, mobile hosts and browsers, as well as its own build tools for Windows and macOS.

[FFCrate documentation](/libraries/storybook/)

## Record the original behavior

Write down Message → update, Subscription and Task pairs. Select a screen with Canvas and an asynchronous result that has competitive queries.

## Port the view

Keep update Rust separate and call it from Scene::update, transfer the tree to Node. Subscriptions and Tick connect via host events. Width/length convert to explicit View restrictions.

## Data and host

Transfer Task to the work package, leave the cancellation and idempotence with the owner. Canvas-primitives transfer to operations and check the output of the GPU shader.

## Compare both versions

Check the state trace, closing the window with an active subscription, the behavior of the system clipboard and the order of the keyboard.

[Project documentation](https://book.iced.rs/)

## Libraries and tools

- [wgpu](/migrate/iced/wgpu/index.md)
- [Druid / Piet](/migrate/iced/druid/index.md)
- [winit](/migrate/iced/winit/index.md)
- [iced_aw](/migrate/iced/iced-aw/index.md)
- [iced Canvas](/migrate/iced/iced-canvas/index.md)
