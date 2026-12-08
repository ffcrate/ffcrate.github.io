# Slot

Replace the current child screen while its surrounding layout and hooks stay mounted.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/slot/) · [Built-in example](/playground/embed/components/slot/)

## JSX

```rust
use ffcrate::{GlobalId, Node, View, component, hooks::Scope, routing::Slot, view};

#[component]
fn example(cx: &mut Scope<'_>, route: &View, page: Node) -> Node {
    let id = GlobalId::new(cx.action("outlet"));
    Slot::new(id).render(cx.model(), route, (), page, |_, outlet| {
        view! { <Column gap={12.0}>
            <Text text="Accountability" bold={true}/>
            {outlet}
        </Column> }
    })
}
```

## Example

```rust
use ffcrate::{GlobalId, Node, View, component, hooks::Scope, routing::Slot, view};

#[component]
fn route_slot(cx: &mut Scope<'_>) -> Node {
    let details = use_state(|| false);
    let switch = on_press(|e| details.update(e, |value| !value));
    let route = if *details.get() {
        "/details/"
    } else {
        "/overview/"
    };
    let view = View {
        window: cx.window(),
        route: route.into(),
    };
    let title = if *details.get() {
        "Project Atlas details"
    } else {
        "Project overview"
    };
    let page = view! { <Text text={title} bold/> };
    let shell_title = knob(cx, "slot", "label");
    let shell = Slot::new(GlobalId::new(45)).render(cx.model(), &view, (), page, |_, outlet| {
        view! {
            <Column gap={10.0}>
                <Text text={shell_title} bold/>
                <Input key={46} placeholder="Enter the note in the common panel."/>
                {outlet}
            </Column>
        }
    });
    view! {
        <Column gap={10.0}>
            {shell}
            <Button key={switch} action={switch} label="Change the screen"/>
        </Column>
    }
}
```

## Methods

- `Slot::new` (`GlobalId`) — Stable common shell ID in the window.
- `render` (`model, view, inputs, page, layout`) — Set the page in the general layout container.
- `dispatch` (`model, action, commands, layout`) — Transmits actions to the shell hook area.

### The general cover

Place the header, menu, or editor alongside `outlet`. Pass a new page when the route changes and retain the same `GlobalId` for the shared layout.

### The limit of updating

FFCrate reuse the built coat until its entries and the values of the model read. If the active menu point affects the look of the coat, transfer it to `inputs`. In the example, enter a note and change the screen.

### File navigation

Export the feature `layout` from `_layout.rs` and put the transferred Slot into the tree. `Match::render_layouts` puts the tables on the catalogues. In the history of File layouts, the Summary and Details switch keeps the blackjack, the calculator and the twist of both logs.

[Rust API](/api/rust/ffcrate/routing/struct.Slot.html)
