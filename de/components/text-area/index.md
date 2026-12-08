# TextArea

Bearbeite mehrere Zeilen. Der Editor wächst bis zur Grenze und scrollt längeren Text darin.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/text-area/) · [Eingebautes Beispiel](/playground/embed/components/text-area/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let comment = use_state(String::new);
    let edit = on(ActionKind::Change, |e| comment.set(e, e.action.value.clone()));
    view! { <TextArea key={edit} action={edit} height={120.0} text={comment.get().as_str()}/> }
}
```

## Beispiel

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn text_area(cx: &mut Scope<'_>) -> Node {
    let note = use_state(|| String::from("Review the layout\nCheck the item count"));
    let edit = on(ActionKind::Change, |e| {
        note.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={8.0}>
            <Field key={edit} action={edit} label="Note of" multiline value={note.get().as_str()}/>
            <Text text={format!("Lines: {}", note.get().lines().count())}/>
        </Column>
    }
}
```

## Methoden

- `height` ( `f32` ) - Anfangshöhe des Mehrlinienbereichs.
- `text / document` ( `String / RichDocument` ) - Gewöhnlicher oder formatierter Anfangsinhalt.
- `action` ( `u64` ) - Aktualisieren Sie die Zeile und das Ereignis des Editors nach Schlüssel.

### Lange Einführung

Wählen Sie TextArea für mehrstündige Kommentare. Aktualisieren Sie die gespeicherten Werte über `Change`. In Form verwenden Sie einen einzelnen Send-Taste, damit Enter eine neue Zeile bleibt.

### Formatierte Szenarien

Übergeben Sie `RichDocument` für formatierten Text, Links und Inline-Objekte in Canvas oder einer nativen Szene. Im DOM verwendet das Textfeld ein HTML-textarea-Element.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.text_area)
