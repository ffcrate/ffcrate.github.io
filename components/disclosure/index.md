# Disclosure

Expand or collapse a content section with a labeled toggle.

Platforms - macOS, Windows, iOS, Android and the web.

[Storybook Controls](/playground/components/disclosure/) · [Built-in example](/playground/embed/components/disclosure/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, content: Node) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="Additional filters" open={*open.get()}>
            {content}
        </Disclosure>
    }
}
```

## Example

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn disclosure(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|event| open.update(event, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="More filters" open={*open.get()}>
            <Text text="Review the selected filters." wrap={true} />
        </Disclosure>
    }
}
```

## Methods

- `new` (`u64, u64, u64, label, content`) — Header and bar keys, action, title and content.
- `open` (`bool`) — Managed state of disclosure.
- `duration_ms` (`u32`) — Duration of disclosure, closure and rotation.
- `enabled` (`bool`) — Manages the availability of the header for action.

### Disclosure and turnaround

The content height and the same icon are animated. Repeated pressing changes direction in the current position. With the system preference for reduced movement, the transition is completed immediately.

### Status and focus

Hand over the stable header and bar keys. `open` During closing, the state of the content is maintained, and its elements cease to take focus and action.

### accordion

Give me a few. `Disclosure` in `Accordion`The owner of the state chooses whether one section or more are open. Use separate keys for nested panels.

[Rust API](/api/rust/ffcrate/struct.Disclosure.html)
