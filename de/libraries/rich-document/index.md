# Dokumente und Markdown

Bearbeite formatierten Text und eingebettete Bilder auf nativen Hosts. Importiere und exportiere die unterstützte Markdown-Syntax.

Plattformen — macOS · Windows .

`RichDocument` speichert Formatierung, Bilder und Inline-Objekte. Der native Editor unterstützt Auswahl und Rückgängig.

Die Markdown-Konvertierung deckt Überschriften, Listen, Links, Code und Bilder ab. Der Browser-Host zeigt eine Textprojektion. Visuelles Bearbeiten gibt es im nativen Editor.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Öffnen Sie Rich Text für Formatierung und Markdown für Import und Export.

## JSX

```rust
use ffcrate::{ActionKind, Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let source = use_state(|| String::from("**Ready** for review."));
    let edit = on(ActionKind::Change, |e| {
        source.set(e, e.action.value.clone())
    });
    let document = RichDocument::from_markdown(source.get());

    view! {
        <Column gap={11.0}>
            <Field key={edit} action={edit} label="Markdown" multiline value={source.get().as_str()}/>
            <Text wrap={true} document={document}/>
        </Column>
    }
}
```

## Verwendung

```rust
use ffcrate::{ActionKind, Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let source = use_state(|| String::from("**Ready** for review."));
    let edit = on(ActionKind::Change, |e| {
        source.set(e, e.action.value.clone())
    });
    let document = RichDocument::from_markdown(source.get());

    view! {
        <Column gap={8.0}>
            <Field key={edit} action={edit} label="Markdown" multiline value={source.get().as_str()}/>
            <Text wrap={true} text={document.plain_text()}/>
        </Column>
    }
}
```

## Rust API

### Dokument und Markdown

- [`RichDocument`](/api/rust/ffcrate/struct.RichDocument.html) Eine Sequenz von formatierten Fragmenten und Inline-Elementen.
- [`RichDocument::from_markdown`](/api/rust/ffcrate/struct.RichDocument.html#method.from_markdown) Erstellt ein Dokument aus dem unterstützten Markdown.
- [`RichDocument::to_markdown`](/api/rust/ffcrate/struct.RichDocument.html#method.to_markdown) Konvertiert das Dokument zurück in Markdown.
- [`TextStyle`](/api/rust/ffcrate/struct.TextStyle.html) Die Form, Farbe und Größe des Fragments.

### Redaktion und Investition

- [`RichCommand`](/api/rust/ffcrate/enum.RichCommand.html) Operationen auf Zuweisung, Formatierung und Geschichte.
- [`InlineImage`](/api/rust/ffcrate/struct.InlineImage.html) - Eingebautes Bild mit Größe, Zuschnitt und Passform.
- [`ImageCrop`](/api/rust/ffcrate/struct.ImageCrop.html) - Rechteckschneiden in den Lappen des Originalbildes.

## Beschränkungen

- Die Semantic DOM-Host veröffentlicht eine Textprojektion. Vorbearbeitung verwendet Canvas. Die vorbearbeitete Gestaltung und eingebauten Visegaten haben Einschränkungen bei der Export in Markdown.
