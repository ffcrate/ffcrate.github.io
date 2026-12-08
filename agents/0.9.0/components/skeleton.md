# Skeleton

Reserve the space a piece of content will occupy while it loads.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/skeleton/) · [Built-in example](/playground/embed/components/skeleton/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, loading: bool) -> Node {
    if loading {
        view! { <Skeleton width={150.0} height={18.0}/> }
    } else {
        view! { <Text text="Data uploaded"/> }
    }
}
```

## Example

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn skeleton(cx: &mut Scope<'_>) -> Node {
    let loading = use_state(|| true);
    let toggle = on_press(|e| loading.update(e, |value| !value));
    let (content, label) = if *loading.get() {
        (
            view! {
                <Column align={Align::Start} gap={8.0}>
                    <Skeleton width={139.0}/>
                    <Skeleton width={98.0}/>
                </Column>
            },
            "Finish the charging",
        )
    } else {
        (view! { <Text text="The summary is ready"/> }, "Load again")
    };
    view! {
        <Column align={Align::Center} gap={12.0}>
            {content}
            <Button key={toggle} action={toggle} label={label}/>
        </Column>
    }
}
```

## Methods

- `height / width` (`f32`) — The size of the cap for the future element.
- `radius` (`f32`) — Rounding. For a round cap, set equal width and height.

### Storage of size

Displace the locks in the same places where the headline, text and image will appear. In the example, turn off the download and check how the locks are changed by content.

### Animation and Semantics

Native and web drawings take into account the preference of reduced movement. The state of download can be announced by text near the area. The hole itself is hidden from the tree of availability DOM.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.skeleton)
