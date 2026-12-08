# Styling

Use color roles that follow the light or dark theme, plus utility classes for spacing, layout and state.

Platforms — macOS · Windows · Web.

Use a semantic role for a color that follows the theme. Pick a fixed shade for a chart series that should stay the same in both themes.

Classes set colors, spacing, layout and interaction states. Rust props can supply measurements and state-dependent values.

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate-gallery
```

In Semantic tokens, compare each role in a light and dark theme. Colors show fixed scales.

## JSX

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} class="p-3 gap-2 bg-accent rounded-lg">
            <Text class="text-on-accent" text="Accent color role"/>
            <Button key={toggle} action={toggle} label="Light / dark"/>
        </Column>
    }
}
```

## Rust API

### Color and theme

- [`Theme`](/api/rust/ffcrate/enum.Theme.html) - Light and dark pattern.
- [`ColorRole::resolve`](/api/rust/ffcrate/enum.ColorRole.html#method.resolve) Chooses the color of the semantic role in a given topic.
- [`Hue`](/api/rust/ffcrate/enum.Hue.html) Fixed scales for graphs and visualization.

### Classes and styles

- [`classes!`](/api/rust/ffcrate/macro.classes.html) Checking utilities at the assembly stage.
- [`StyleRule`](/api/rust/ffcrate/struct.StyleRule.html) The value of the property with the condition of application.
- [`Node::theme`](/api/rust/ffcrate/struct.Node.html#method.theme) - Assigns a theme to a subtree.

## Limitations

- Use the status of the interface ColorRole. For a fixed data scale, take a shade from Hue.
