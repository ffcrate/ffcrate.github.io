# Symbole und Icon Studio

Konvertiere SVG-Konturen in eine TrueType-Schrift, vergleiche Glyphen mit ihren SVGs und generiere typisierte Symbolnamen.

Plattformen — macOS · Windows · Web.

Die CLI erzeugt aus SVG-Konturen eine Schrift und benannte Rust-Glyphen. In Icon Studio vergleichst du SVG und fertige Glyphe in scrollbaren Rastern.

Registriere mehrere Symbolschriften in einer App. Wähle Größe und Farbe für jede Verwendung einer Glyphe.

## Schnellstart

Von der Wurzel des Reservatoriums

```sh
cargo run --locked --offline -p ffcrate-icon-font --bin ffcrate-icon -- \
  --family "Factory Navigation" --enum NavIcon \
  --out target/docs-icons/navigation.ttf --bindings target/docs-icons/navigation.rs \
  --preview-dir target/docs-icons/originals \
  apps/storybook/assets/icon-source/arrow-left.svg \
  apps/storybook/assets/icon-source/arrow-right.svg \
  apps/storybook/assets/icon-source/sidebar.svg
```

In target/docs-icons werden ein Schriftwort, eine angezeigte Rust-Anzeige und die Ausgangs-Präven erscheinen.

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

## Verwendung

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

### Kompilier

- [`compile`](/api/rust/ffcrate_icon_font/fn.compile.html) - Erstellt TTF und Rust Beschreibung aus lokalen Quellen.
- [`Options`](/api/rust/ffcrate_icon_font/struct.Options.html)-Familie, enum-Name und vorhandene Basisschrift.
- [`Pack`](/api/rust/ffcrate_icon_font/struct.Pack.html) Compilation Ergebnis und Glyphendaten.

### Anschluss und Zeichnung

- [`register_font`](/api/rust/ffcrate/desktop/fn.register_font.html) - Verbindet Ihre Schriftart in der nativen Anwendung.
- [`IconGlyph`](/api/rust/ffcrate/trait.IconGlyph.html) Typisierte Übereinstimmung des Symbols und der Familie.
- [`Node::icon`](/api/rust/ffcrate/struct.Node.html#method.icon) - Zeichnet eine Glyphe mit Thema und Größe.

## Beschränkungen

- Wenn Sie kombinieren, geben Sie statische TrueType in --base. Die Farbe der ursprünglichen SVG wird im Original für die Vergleich gespeichert und der generierte Glif erfährt die Farbe des Knoten.
