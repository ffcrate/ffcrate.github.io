# DevTools

Inspect the mounted tree, edit supported hook values and profile renders, memory and thread callback rates.

Platforms — macOS · Windows · Web.

In a debug build, select a mounted node to inspect its hook slots and edit values the inspector supports. The Profiler records component evaluation and tree changes.

Each thread graph counts completed display or event-loop callbacks per second. Inspect memory and the number of views in separate counters.

## Quick start

Debug profile from the root of repository

```sh
FFCRATE_WEB_PROFILE=web-dev ./scripts/build-web-storybook.sh target/storybook-web-dev
./target/web-dev/ffcrate-web-storybook serve target/storybook-web-dev 127.0.0.1:4387
```

Open Counter and choose Inspect. Select CounterView in Components and record the next change in Profiler.

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let next = on_press(|e| {
        count.update(e, |value| value.saturating_add(1))
    });
    let current = *count.get();
    use_debug_value(|| current.to_string());

    let row = |value| view! { <Text key={22} text={format!("Actions: {value}")}/> };
    let previous = Dom::new(&row(current.saturating_sub(1)));
    let patch = Dom::new(&row(current)).patches(&previous);
    view! {
        <Column gap={9.0}>
            {row(current)}
            <Button key={next} action={next} label="Update one node"/>
            <Text wrap={true} text={patch} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let next = on_press(|e| {
        count.update(e, |value| value.saturating_add(1))
    });
    let current = *count.get();
    use_debug_value(|| current.to_string());

    let row = |value| view! { <Text key={22} text={format!("Actions: {value}")}/> };
    let previous = Dom::new(&row(current.saturating_sub(1)));
    let patch = Dom::new(&row(current)).patches(&previous);
    view! {
        <Column gap={8.0}>
            {row(current)}
            <Button key={next} action={next} label="Update one node"/>
            <Text wrap={true} text={patch}/>
        </Column>
    }
}
```

## Rust API

### Connection and Tree

- [`Application::devtools`](/api/rust/ffcrate/desktop/struct.Application.html#method.devtools) - Connects the inspector to the debug host.
- [`Inspector`](/api/rust/ffcrate/devtools/struct.Inspector.html) - Pictures of the tree, state and calculations.
- [`Scope::use_debug_value`](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_debug_value) Name and value for the selected copy.

### Streams and Measures

- [`ThreadMonitor::probe`](/api/rust/ffcrate/devtools/struct.ThreadMonitor.html#method.probe) - Registers the application-controlled stream.
- [`ThreadProbe`](/api/rust/ffcrate/devtools/struct.ThreadProbe.html) - Collects feedback from the flow cycle.
- [`FrameCounter`](/api/rust/ffcrate/devtools/struct.FrameCounter.html) Collects the frequency of callback execution.

## Limitations

- The web panel measures the requestAnimationFrame main stream and registered Web Workers. In the native host, their own streams are visible after registration probe.
