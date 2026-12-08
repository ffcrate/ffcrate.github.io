# Fast Refresh

Reload a compatible Rust scene in development while the native host keeps its state.

Platforms — macOS · Windows.

The development host watches the scene package and rebuilds it incrementally. It loads the new module after checking its ABI.

Keep compatible keys and state types when you edit a view or handler. Changes to the host or scene ABI need a new host build.

## Quick start

macOS or Windows · Debug profile

```sh
cargo run --locked --offline -p ffcrate-gallery
```

In the native host, leave the text in the field and then change the signature to apps/storybook/scene. The next work set will replace the scene.

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! {
        <Column gap={9.0}>
            <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
            <Button key={replace} action={replace} label="Switch view version"/>
            <Text wrap={true} text="The draft keeps its state under key 41."/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! { <Column gap={8.0}>
        <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
        <Button key={replace} action={replace} label="Switch view version"/>
    </Column> }
}
```

## Rust API

### Host and Connection

- [`Watch`](/api/rust/ffcrate/live/struct.Watch.html) Registers the paths to be followed during development.
- [`Reloadable`](/api/rust/ffcrate/live/struct.Reloadable.html) - Replaces the implementation of the scene with a ready-made compatible assembly.
- [`export_scene!`](/api/rust/ffcrate/macro.export_scene.html) - Exports the input point of the replacement module.
- [`Scene::refresh`](/api/rust/ffcrate/trait.Scene.html#method.refresh) - Gives the host the opportunity to accept a scene update.

## Limitations

- After changing the ABI, host types or native resources host needs to be reassembled. Local effects are loaded and recorded again after a successful replacement of the scene.
