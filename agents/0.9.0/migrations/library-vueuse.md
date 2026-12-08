# VueUse → FFCrate

Library · Needs an adapter

22,403 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/vueuse/vueuse)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `useWindowSize, useElementSize, useMediaQuery` | use_dimensions, use_viewport, host measures |
| `useEventListener, useStorage, useDebounceFn` | use_effect, store, application timer |

## Port the feature

Divide composables into host subscriptions, compute, and browser-only capabilities. For each useEventListener/useStorage/useMediaQuery, ask the owner, implementation, and fallback.

### Window, viewport and measurements

For workspace solutions, use window sizes, for browser media features, provide a separate adapter.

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

Check the resize count without an intermediate negative size.

[Example reference](/libraries/hooks/#api)

### Media, Events and Cleanup

Move your composables to their lifetimes. Record events through cleanup; debounce when unmounted.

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

Close the screen before the timer is triggered and check for no effect.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check re-entry subscription, cleanup, SSR without window objects, and unknown devices.

## What FFCrate supports

VueUse utilities are individually matched to a hook, system module, or proprietary code.

[FFCrate documentation](/libraries/hooks/) · [Primary source](https://vueuse.org/guide/)
