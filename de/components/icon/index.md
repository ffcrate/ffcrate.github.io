# Icon

Rendere eine Glyphe aus einem typisierten Symbolsatz in gewählter Größe und Farbe.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/icon/) · [Eingebautes Beispiel](/playground/embed/components/icon/)

## JSX

```rust
use crate::ControlIcon;
use ffcrate::{IconSize, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row gap={7.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::M}/>
            <Text text="Verified"/>
        </Row>
    }
}
```

## Beispiel

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

## Methoden

- `Node::icon` ( `impl IconGlyph` ) - Der Wert von enum aus einer Reihe von Icons.
- `icon_size` ( `IconSize` ) - Glyphengröße von Xs bis Xl.
- `color_role` ( `ColorRole` ) - Die Farbe der monochromen Glyphe.

### Typisierte Glyph

Importieren Sie einum aus dem generierten Pack der Ikonen und übertragen Sie die spezifische Wert in `Node::icon`. Der Typ speichert den Symbolcode und die Schriftfamilie, so dass zwei Sets auf einem Bildschirm verwendet werden können.

### Farbe und verfügbare Name

`icon_size` zeigt Größe und Grenzen gleichzeitig. Farbe die Rolle des Themas festlegen. Die Ikon ohne Begleittext geben Sie einen Namen oder legen Sie sie in `Button::icon` mit dem Namen der Aktion.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.icon)
