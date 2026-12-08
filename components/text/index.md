# Text

Show a label, paragraph or heading with the font and wrapping your layout needs.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/text/) · [Built-in example](/playground/embed/components/text/)

## JSX

```rust
use ffcrate::{Node, Semantic, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, heading: &str) -> Node {
    view! { <Text semantic={Semantic::Heading(2)} font_size={22.0} bold={true} text={heading}/> }
}
```

## Example

```rust
use ffcrate::{Node, hooks::Scope, view};

fn text(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column gap={7.0}>
            <Heading level={2} text="Project summary" font_size={22.0} bold/>
            <Text text="Recent updates and activity by project" wrap/>
        </Column>
    }
}
```

## Methods

- `text` (`impl Into<String>`) — Contents of the text.
- `font / font_size / bold` (`String / f32 / bool`) — Headset, size and saturation.
- `wrap` (`bool`) — Breaks the text into several lines along the width of the node.

### typographics

Use `heading(level)` for the document headlines and `label()` for the ordinary text. `font_size`, `bold` and `color_role` manage drawing regardless of the HTML semantics.

### Long signs

Turn `wrap(true)` and give the parent a limited width. Select the meaning role of the color so that the signature retains the appropriate contrast when changing the theme.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.label)
