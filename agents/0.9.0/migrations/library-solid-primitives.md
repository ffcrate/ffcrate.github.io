# Solid Primitives → FFCrate

Library · Needs an adapter

1,580 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/solidjs-community/solid-primitives)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `createResizeObserver, createElementSize` | `use_dimensions, use_viewport` |
| `makeEventListener, makePersisted, createRoot` | use_effect, cleanup and store |

## Port the feature

Identify the browser primitives used. Subscriptions and network handlers connect to the owner of the scene, clean computing move to memo.

### Primitives of measurement and resize

For window layout, use the measurement of the workspace. Observe the element dimensions in the appropriate layout of the host.

`use_dimensions.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn window_size(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let width = cx
        .use_dimensions()
        .map_or(0.0, |size| size.content().width());
    let status = if width >= 700.0 { "Wide" } else { "Compact" };
    ffcrate::view! { <Text text={status} /> }
}
```

**Check your changes**

Change the size of the window twice and check the compact mode.

[Example reference](/libraries/hooks/#api)

### Storage, events and scope

Select the lifecycle primitives you want, and move the subscription along with the cleanup. Record persistent settings in a separate action.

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

Remove the component and repeat the external event.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check the cleanup when leaving the route, re-subscription and behavior in the SSR.

## What FFCrate supports

Sources linked to browser APIs, check by host and transfer separately.

[FFCrate documentation](/libraries/hooks/) · [Primary source](https://primitives.solidjs.community/)
