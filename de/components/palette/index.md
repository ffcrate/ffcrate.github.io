# Palette

Wähle einen Farbton aus einer Skala oder eine Rolle, die dem aktuellen Theme folgt.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/palette/) · [Eingebautes Beispiel](/playground/embed/components/palette/)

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

## Beispiel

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

## Methoden

- `ColorRole::shade` ( `Theme → (Hue, u16)` ) - Zeigt den Umfang und das Stadium der Rolle in dem gewählten Thema an.
- `ColorRole::resolve / Hue::color` ( `Theme / u16 → Color` ) - Gibt die Farbe der Rolle oder den konstanten Farbton der Skala zurück.
- `Node::theme` ( `Theme` ) - Gibt ein helles oder dunkles Thema für einen Unterbaum an.

### Rollen des Themas

Stellen Sie die Farbe des Button und Text durch Rollen, zum Beispiel `Accent` und `OnAccent`. Wenn Sie ein Thema ändern FFCrate zeigt die notwendigen Farbtonen. Im Beispiel kopieren Sie die Rolle oder ihre aktuelle Farbe.

### Fester Farbton

`Hue::color` wählt einen bestimmten Grad der Skala aus. Verwenden Sie es für eine konstante Firmengraube. Status, neutraler Hintergrund und normaler Text sind besser zu stellen `ColorRole`.

[Rust API](/api/rust/ffcrate/enum.ColorRole.html)
