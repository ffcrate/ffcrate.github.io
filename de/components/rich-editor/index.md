# RichDocument-Editor

Bearbeite formatierten Text und Inline-Objekte in einem nativen Textfeld.

Die Plattformen sind macOS, Windows und Canvas/Wasm.

[Storybook-Steuerungen](/playground/components/rich-editor/) · [Eingebautes Beispiel](/playground/embed/components/rich-editor/)

## JSX

```rust
use ffcrate::{Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, document: RichDocument) -> Node {
    let editor = cx.action("editor");
    view! { <TextArea key={editor} document={document} height={132.0}/> }
}
```

## Beispiel

```rust
use ffcrate::{Node, RichDocument, TextStyle, hooks::Scope, view};

fn rich_editor(_cx: &mut Scope<'_>) -> Node {
    let document = RichDocument::new()
        .span(
            "Project Atlas",
            TextStyle {
                bold: Some(true),
                size: Some(17.0),
                ..TextStyle::default()
            },
        )
        .text("\nAdd a note to the draft.");
    view! {
        <TextArea key={25} height={110.0} document={document}
                  accessible_name="Formated note"/>
    }
}
```

## Methoden

- `span` ( `(text, TextStyle)` ) - Fragment mit Farbe, Größe und Formatierung.
- `image / widget` ( `InlineImage / (Node, Size and text)` ) - Ein Bild oder ein beliebiger Knoten innerhalb einer Zeile.
- `Node::document` ( `RichDocument` ) - Hängt ein Dokument an ein Eingabefeld oder einen Textknoten an.

### Text und Inline-Objekte

Übertragen Sie ein Dokument mit normalen und formatierten Fragmente an den Editor. `InlineImage` speichert Größe, Schaltmodus und Schnittbereich. `widget` enthält die Knochen und beschreibt die Größe und Unterschrift.

### Verpackung und Erhaltung

Speichern Sie die Fotos `RichChange` zusammen mit den Berichtsdaten. Die Kommandos `RichCommand` werden für die Abteilung und Bearbeitung des Dokuments verwendet. Die Abteilungsläufe werden in den UTF-8-Bitten des logischen Textes berücksichtigt.

[Rust API](/api/rust/ffcrate/struct.RichDocument.html)
