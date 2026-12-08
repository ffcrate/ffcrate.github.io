# Icons and Icon Studio

Convert SVG outlines to a TrueType font, compare glyphs with their SVGs and generate typed icon names.

Platforms — macOS · Windows · Web.

The CLI turns SVG outlines into a font and named Rust glyphs. In Icon Studio, compare the source SVG and generated glyph in scrollable grids.

Register multiple icon fonts in one app. Choose the size and color for each use of a glyph.

## Quick start

From the root of the repository

```sh
cargo run --locked --offline -p ffcrate-icon-font --bin ffcrate-icon -- \
  --family "Factory Navigation" --enum NavIcon \
  --out target/docs-icons/navigation.ttf --bindings target/docs-icons/navigation.rs \
  --preview-dir target/docs-icons/originals \
  apps/storybook/assets/icon-source/arrow-left.svg \
  apps/storybook/assets/icon-source/arrow-right.svg \
  apps/storybook/assets/icon-source/sidebar.svg
```

In target/docs-icons will appear a font, typed Rust-reclamation and the outcome prefix.

## JSX

```rust
use ffcrate::{Align, ColorRole, IconSize, Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::ControlIcon;

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let confirmed = use_state(|| false);
    let toggle = on_press(|e| confirmed.update(e, |value| !value));
    let (glyph, color) = if *confirmed.get() {
        (ControlIcon::Checkmark, ColorRole::Positive)
    } else {
        (ControlIcon::Moon, ColorRole::Accent)
    };

    view! {
        <Column align={Align::Center} gap={8.0}>
            <Icon glyph={glyph} icon_size={IconSize::L} color_role={color}/>
            <Button key={toggle} action={toggle} label="Change glyph"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::ControlIcon;

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let confirmed = use_state(|| false);
    let toggle = on_press(|e| confirmed.update(e, |value| !value));
    let (glyph, color) = if *confirmed.get() {
        (ControlIcon::Checkmark, ColorRole::Positive)
    } else {
        (ControlIcon::Moon, ColorRole::Accent)
    };

    view! {
        <Button key={toggle} action={toggle} label="Glyph from TTF"
                leading={<Icon glyph={glyph} color_role={color}/>}/>
    }
}
```

## Rust API

### Compilator

- [`compile`](/api/rust/ffcrate_icon_font/fn.compile.html) - Builds TTF and Rust description from local sources.
- [`Options`](/api/rust/ffcrate_icon_font/struct.Options.html) Family, enum name and existing base font.
- [`Pack`](/api/rust/ffcrate_icon_font/struct.Pack.html) Compilation result and glyph data.

### Connection and drawing

- [`register_font`](/api/rust/ffcrate/desktop/fn.register_font.html) - Connects your font in the native application.
- [`IconGlyph`](/api/rust/ffcrate/trait.IconGlyph.html) Typed correspondence of the symbol and the family.
- [`Node::icon`](/api/rust/ffcrate/struct.Node.html#method.icon) - Draws a glyph with theme and size.

## Limitations

- When combined, give the static TrueType to --base. The color of the original SVG is kept in the original for comparison and the generated glif inherits the colour of the nodes.
