# Koin → FFCrate

Library · Can be moved

10,032 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/InsertKoinIO/koin)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `module, single, factory` | Services, traits and life-span owners |
| `main scope, scoped, test module` | provide_services and isolated fixtures |

## Port the feature

Compare single/factory/scope. Use Services::scope for override and your own designers for factories. Once, set the process composition and test dependencies.

### Modules and typed dependencies

Match the interface in Kotlin with Rust trait. For a factory, explicitly create an object when you build the desired scope.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Check your changes**

Replace the adapter in the test area and return to the original.

[Example reference](/libraries/hooks/#api)

### Scoped instances and test

The area of the screen through provide_services contains only local changes, the rest of the anchors are inherited.

**Check your changes**

Check that after leaving the area, the original service returns.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check for a different instance for two windows, override in the daughter tree and no cyclic block at start-up.

## What FFCrate supports

Car scanning and container lifecycle Koin are not portable.

[FFCrate documentation](/guides/architecture/) · [Primary source](https://insert-koin.io/docs/reference/introduction/)
