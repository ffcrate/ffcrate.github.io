# Jetpack Compose → FFCrate

UI-tulkit · Partial coating

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `@Composable, Modifier, LazyColumn` | Node, View and Content Features |
| `remember, LaunchedEffect, DisposableEffect` | `Scope, use_state, use_effect` |

## Port the feature

Transfer composables, Modifier layout/input semantics, and rememberSaveable to Node, GestureDetector, hooks, and explicit saved snapshot. Check the flat, LazyColumn, and nested scrolling trees individually.

### Composable and slots

Transmit the inputs as Rust values. Receive the child for the slot component; save the list ID from the model.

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

Compare the substitution of two different lines.

### Recomposition, remember and effects

Slots are the names of hooks. Effects are the external work of commit, dependencies are needed to re-register.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Check your changes**

Check the re-creation with a new key and the life cycle of the effect.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check TalkBack, RTL and Android Back shipping after recomposition and turn.

## What FFCrate supports

AndroidView and built-in surfaces need a native adapter. Compose Runtime doesn't run.

[FFCrate documentation](/libraries/layout/) · [Primary source](https://developer.android.com/compose)
