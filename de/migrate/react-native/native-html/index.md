# React Native Render HTML → FFCrate

Bibliothek · Teilabdeckung

3.653 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/meliorence/react-native-render-html)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `RenderHTML, source, tagsStyles` | ffcrate-html und Link Policy |
| `custom HTMLElementModel, renderers, images` | RichDocument, Image und Adapter Nodes |

## Funktion portieren

Separate HTML-Quellen, erlaubte Attribute, Links und benutzerdefinierte Renderer. Unterstütztes HTML über ffcrate-html verschieben. Verwenden Sie für eine komplexe Seite WebView oder explizite Node.

### HTML und sichere Links

Legen Sie eine Teilmenge von Markup und einen Adapter für externe Links beiseite. HTML-Stile führen zu einem unterstützten Look mit Host im Auge.

`rich_editor.rs`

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

**Änderungen überprüfen**

Überprüfen Sie den Titel, die Liste und die Handhabung eines unbekannten Elements.

[Referenz zum Beispiel](/de/components/rich-editor/)

### Integrierte Bilder und benutzerdefinierte Renderer

Wählen Sie die Bildressource aus dem Markup und passen Sie die Größe und Passform an.

`image.rs`

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn image(cx: &mut Scope<'_>) -> Node {
    let cover = use_state(|| false);
    let fit = on_press(|e| cover.update(e, |value| !value));
    let (mode, label) = if *cover.get() {
        (ImageFit::Cover, "to register")
    } else {
        (ImageFit::Contain, "fill in")
    };
    view! {
        <Column gap={8.0}>
            <Image src="/assets/preview/press.png" accessible_name="Illustration of the print" height={122.0} fit={mode}/>
            <Button key={fit} action={fit} label={label}/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie die nicht verfügbare Ressource und den langen Text um das Bild.

[Referenz zum Beispiel](/de/components/image/)

## Ergebnis prüfen

Schauen Sie sich langen Text, Listen, Linkverarbeitung, unerwartete Attribute und RTL an.

## Was FFCrate unterstützt

Das Browser-CSS-Modell und die benutzerdefinierte Renderer React Native-Registrierung werden nicht automatisch neu erstellt.

[FFCrate-Dokumentation](/de/api/#ffcrate-html) · [Primärquelle](https://meliorence.github.io/react-native-render-html/)
