# Threads and tasks

Run work on named background workers and send progress, results or cancellation back to the scene.

Platforms — macOS · Windows · Web.

Register a program with the host and start it from an action handler. The scene receives progress or a result as an action.

The desktop host runs background work on native threads. Web Storybook runs Wasm work in a Web Worker. DevTools lists registered loops.

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate-gallery
```

In Thread load, start two flows. Turn the UI elements until progress comes into the scene.

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let job = use_worklet(1);
    let progress = use_state(|| String::from("Ready to start"));
    let running = use_state(|| false);
    let start = on_press(|e| {
        running.set(e, true);
        progress.set(e, String::from("Starting…"));
        job.spawn(e);
        job.run(e, "4");
    });
    cx.on_worklet(&job, |e| {
        let kind = e.action.kind;
        if !e.action.value.is_empty() {
            progress.set(e, e.action.value.clone());
        }
        if kind != ActionKind::WorkletStarted && kind != ActionKind::WorkletProgress {
            running.set(e, false);
        }
    });
    let status = progress.get().as_str();

    view! {
        <Column gap={10.0}>
            <Text text={status} wrap={true}/>
            <Button key={start} action={start} label="Count items in the background" enabled={!*running.get()}/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let job = use_worklet(1);
    let progress = use_state(|| String::from("Ready to start"));
    let running = use_state(|| false);
    let start = on_press(|e| {
        running.set(e, true);
        progress.set(e, String::from("Starting…"));
        job.spawn(e);
        job.run(e, "4");
    });
    cx.on_worklet(&job, |e| {
        let kind = e.action.kind;
        if !e.action.value.is_empty() {
            progress.set(e, e.action.value.clone());
        }
        if kind != ActionKind::WorkletStarted && kind != ActionKind::WorkletProgress {
            running.set(e, false);
        }
    });
    let status = progress.get().as_str();

    view! {
        <Column gap={6.0}>
            <Button key={start} action={start} label="Count items in the background" enabled={!*running.get()}/>
            <Text text={status} wrap={true}/>
        </Column>
    }
}
```

## Rust API

### From the scene

- [`Scope::use_worklet`](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_worklet) Links the named stream to the component instance.
- [`Worklet`](/api/rust/ffcrate/hooks/struct.Worklet.html) Sends start, cancel and stop commands.
- [`WorkletCommand`](/api/rust/ffcrate/enum.WorkletCommand.html) - The command protocol between the stage and the host.
- [`Scope::on_worklet`](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_worklet) Processes host events in the context of a component.

### Host and background tasks

- [`Application::worklet`](/api/rust/ffcrate/desktop/struct.Application.html#method.worklet) - Registers the processor with the program ID.
- [`WorkletContext`](/api/rust/ffcrate/desktop/struct.WorkletContext.html) It transmits progress and provides a cancellation signal.
- [`Worker`](/api/rust/ffcrate/desktop/struct.Worker.html) Adjusts the periodic background work of the host.

## Limitations

- The processor must check the cancellation signal and finish between portions. Web history runs its programs in Web Workers.
