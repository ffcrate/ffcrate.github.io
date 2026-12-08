# flutter_hooks → FFCrate

Library · Partial coverage

3,327 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/rrousselGit/flutter_hooks)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `HookWidget, useState, useMemoized` | `Scope, use_state, use_memo` |
| `useEffect, useTextEditingController` | use_effect, ElementRef and cleanup |

## Port the feature

Move the useState/useMemoized/useEffect/useRef as intended. AnimationController, ScrollController and focus owner are replaced with FFCrate platform interfaces.

### HookWidget, useState and useMemoized

Replace the call order storage with named slots, depending on whether you turn on any changing inputs.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**Check your changes**

Add a new visual node and check the old state.

[Example reference](/libraries/hooks/#api)

### useEffect, controller and dispose

Divide the input controller by field value and imperative host commands, link the external subscription cleanup to effect.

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

Check focus and no subscription after leaving.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check the sequence of effects, cleanup and use of ref after unmounting.

## What FFCrate supports

It is not compatible with Dart hooks and ready-made controller hooks.

[FFCrate documentation](/libraries/hooks/) · [Primary source](https://pub.dev/packages/flutter_hooks)
