# Markdown

Konvertiere unterstützte Markdown-Blöcke und Inline-Formatierung in beide Richtungen mit RichDocument.

Plattformen - Transformieren Sie sich über alle Plattformen hinweg. Ein Beispiel für einen Editor in Canvas/ Wasm .

[Storybook-Steuerungen](/playground/components/markdown/) · [Eingebautes Beispiel](/playground/embed/components/markdown/)

## JSX

```rust
use ffcrate::{Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, source: &str) -> Node {
    let document = use_memo(source.to_owned(), || RichDocument::from_markdown(source));
    view! { <Text document={(*document).clone()} wrap={true}/> }
}
```

## Beispiel

```rust
use ffcrate::{ActionKind, Node, RichDocument, component, hooks::Scope, view};

#[component]
fn markdown(cx: &mut Scope<'_>) -> Node {
    let source = use_state(|| String::from("**Project Atlas**\n\nThe draft is ready."));
    let edit = on(ActionKind::Change, |e| {
        source.set(e, e.action.value.clone())
    });
    let document = RichDocument::from_markdown(source.get());
    view! {
        <Column gap={10.0}>
            <Field key={edit} action={edit} label="Markdown" multiline value={source.get().as_str()}/>
            <Text document={document}/>
        </Column>
    }
}
```

## Methoden

- `from_markdown` ( `&str → RichDocument` ) - Leset unterstützte Markdown-Elemente.
- `to_markdown` ( `&self → String` ) — Bewahrt die tragbare textuelle Darstellung bei.

### Import und Export

Verwenden Sie Markdown für Titel, Listen, Links, Abschnitte und Bilder. In dem Beispiel ändert der Ausgangstext das Dokument im unteren Feld.

### Speicherung des Dokuments

Behalten Sie das ursprüngliche RichDocument, um Farben, Schriftgrößen, eingebettete Widgets oder Bildausschnitte zu erhalten. Der Markdown-Export liefert eine portable Textfassung.

[Rust API](/api/rust/ffcrate/struct.RichDocument.html#method.from_markdown)
