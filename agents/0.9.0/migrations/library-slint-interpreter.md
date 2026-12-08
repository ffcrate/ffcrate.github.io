# Slint Interpreter → FFCrate

Library · Need to be added

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `ComponentCompiler, ComponentInstance` | view!, Scene and compile-time layout |
| `Slint live preview, runtime source load` | `FFCrate preview, debug scene replacement` |

## Port the feature

Capture the ability to download custom .slint files. Compile the interface in Rust and use Fast Refresh scene replacements when developing. In runtime scenarios, limit inputs to subject schema.

### Loading UI and binding properties

Extract structure, binding and callback from .slint to typed Rust. Dynamically loaded screens rate separately under contract.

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

Compare the input property and the callback of the original scene.

### Editing work cycle

Move the live preview to the dev cycle on the same fixtures. For runtime configuration, choose a supported data model instead of program text.

`fast_refresh.rs`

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

**Check your changes**

Change the signature and check to see if the fortune is still in the debugging scene.

[Example reference](/libraries/fast-refresh/)

## Verify the result

Check for failure to an unknown option, state saving when refreshed, and allowed dynamic data forms.

## What FFCrate supports

FFCrate does not contain a declarative UI interpreter for user files.

[FFCrate documentation](/libraries/fast-refresh/) · [Primary source](https://docs.slint.dev/latest/docs/rust/slint_interpreter/)
