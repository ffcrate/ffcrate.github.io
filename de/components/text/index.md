# Text

Zeige eine Beschriftung, einen Absatz oder eine Überschrift mit passender Schrift und Umbruch.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/text/) · [Eingebautes Beispiel](/playground/embed/components/text/)

## JSX

```rust
use ffcrate::{Node, Semantic, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, heading: &str) -> Node {
    view! { <Text semantic={Semantic::Heading(2)} font_size={22.0} bold={true} text={heading}/> }
}
```

## Beispiel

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

## Methoden

- `text` ( `impl Into<String>` ) — Inhalt des Textes.
- `font / font_size / bold` ( `String / f32 / bool` ) - Headset, Größe und Sättigung.
- `wrap` ( `bool` ) - Zerlegt den Text in mehrere Zeilen entlang der Breite des Knotens.

### Typografie

Verwenden Sie `heading(level)` für die Dokumenten-Titel und `label()` für den üblichen Text. `font_size`, `bold` und `color_role` bewirken das Zeichnen unabhängig von der HTML-Semantik.

### Langste Unterschriften

Aktivieren `wrap(true)` und geben Sie dem Elternteil eine begrenzte Breite. Wählen Sie die sinnvolle Rolle der Farbe aus, damit die Unterschrift den entsprechenden Kontrast beim Themawechsel bewahrt.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.label)
