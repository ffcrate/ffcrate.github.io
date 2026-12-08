# Dagger / Hilt → FFCrate

Library · Needs an adapter

17,689 GitHub · Dagger stars at 2026-12-04. [Source of indicator](https://github.com/google/dagger)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `@Module, @Binds, @Qualifier` | Services, Rust trait or new type |
| `@AndroidEntryPoint, @TestInstallIn` | Host composition and provide_services |

## Port the feature

Translate module/bindings, scoped singletons and qualifiers into constructors and typed Services. Android Activity/Service stores platform bridge dependencies.

### Bindings, scopes and qualifiers

Reduce binding to Rust-type, and divide ambiguous instances with new types. Specify the area of the application or screen.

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

Working and test instances are allowed in their respective fields.

[Example reference](/libraries/hooks/#api)

### Components and test substitutions

The host creates the root area. The screen receives only the desired ports, the test replaces one port through the daughter scope.

**Check your changes**

Run the scene with inaccessible service and fixture.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check out test override, missing service error, multiple window scope, and Activity recreate.

## What FFCrate supports

The annotations and the Dagger graph are not automatically compiled for Rust.

[FFCrate documentation](/guides/architecture/) · [Primary source](https://dagger.dev/hilt/)
