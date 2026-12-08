# Palette

Choose a color scale or a semantic role that follows the current theme.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/palette/) · [Built-in example](/playground/embed/components/palette/)

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! { <Column background_role={ColorRole::Surface} class="p-3 rounded-lg">
        <Text color_role={ColorRole::Positive} text="Task complete"/>
    </Column> }
}
```

## Example

```rust
use ffcrate::{ColorRole, Node, Track, hooks::Scope, view};

fn palette(cx: &mut Scope<'_>) -> Node {
    let highlighted = match knob(cx, "palette", "tone") {
        "positive" => ColorRole::Positive,
        "danger" => ColorRole::Danger,
        _ => ColorRole::Accent,
    };
    let height = knob(cx, "palette", "scale").parse::<f32>().unwrap_or(36.0);
    let swatches = [
        (highlighted.name(), highlighted, ColorRole::OnAccent),
        ("Surface", ColorRole::Surface, ColorRole::Text),
        ("Control", ColorRole::Control, ColorRole::Text),
    ]
    .map(|(name, background, text)| {
        view! {
            <Text text={name} height={height} font_size={12.0} padding={8.0} radius={8.0}
                  background_role={background} color_role={text}/>
        }
    });
    view! {
        <Grid class="gap-2" columns={[Track::Fr(1.0); 3]}>{swatches}</Grid>
    }
}
```

## Methods

- `ColorRole::shade` (`Theme → (Hue, u16)`) — Shows the scale and stage of the role in the chosen topic.
- `ColorRole::resolve / Hue::color` (`Theme / u16 → Color`) — Returns the color of the role or the constant hue of the scale.
- `Node::theme` (`Theme`) — Specifies a light or dark theme to a subtree.

### Roles of Theme

Set the color of the button and text through roles, for example `Accent` and `OnAccent`. When you change a theme FFCrate it gives the necessary shades. In the example, copy the role or its current color.

### Fixed shade

`Hue::color` chooses a specific scale. Use it for a constant firm color. Statues, neutral background and ordinary text are more convenient to set through `ColorRole`.

[Rust API](/api/rust/ffcrate/enum.ColorRole.html)
