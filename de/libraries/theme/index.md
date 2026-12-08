# Gestaltung

Verwende Farbrollen für helle und dunkle Themes und Utility-Klassen für Abstände, Layout und Zustände.

Plattformen — macOS · Windows · Web.

Nutze eine semantische Rolle für Farben, die dem Theme folgen. Wähle einen festen Farbton für eine Diagrammreihe, die in beiden Themes gleich bleiben soll.

Klassen setzen Farben, Abstände, Layout und Interaktionszustände. Rust-Props liefern Messwerte und zustandsabhängige Werte.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate-gallery
```

In Semantic Tokens vergleichen Sie jede Rolle in einem leichten und dunklen Thema. Farben zeigen festen Skalen.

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

## Verwendung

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

### Farbe und Thema

- [`Theme`](/api/rust/ffcrate/enum.Theme.html) - Licht und dunkle Muster.
- [`ColorRole::resolve`](/api/rust/ffcrate/enum.ColorRole.html#method.resolve) Wählt die Farbe der semantischen Rolle in einem bestimmten Thema.
- [`Hue`](/api/rust/ffcrate/enum.Hue.html) Feste Skalen für Graphen und Visualisierung.

### Klassen und Stile

- [`classes!`](/api/rust/ffcrate/macro.classes.html) Prüfung von Dienstprogrammen in der Montagephase.
- [`StyleRule`](/api/rust/ffcrate/struct.StyleRule.html) Der Wert der Eigenschaft mit der Bedingung der Anwendung.
- [`Node::theme`](/api/rust/ffcrate/struct.Node.html#method.theme) - Weist einem Unterbaum ein Thema zu.

## Beschränkungen

- Verwenden Sie den Status des Interfaces ColorRole. Für eine festen Datenskala nehmen Sie einen Schatten aus Hue.
