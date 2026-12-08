# Input

Bearbeite eine Textzeile und sende Änderungen an die Szene.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/input/) · [Eingebautes Beispiel](/playground/embed/components/input/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let value = use_state(String::new);
    let edit = on(ActionKind::Change, |e| value.set(e, e.action.value.clone()));
    view! { <Input key={edit} action={edit} text={value.get().as_str()} placeholder="Find an order."/> }
}
```

## Beispiel

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn input(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        query.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={9.0}>
            <Input key={edit} action={edit} accessible_name="Find a project" placeholder="Project" text={query.get().as_str()}/>
            <Text text={format!("Search: {}", query.get())}/>
        </Column>
    }
}
```

## Methoden

- `key / action` ( `u64` ) - Stable Editor Key und Ereignis-ID.
- `text / placeholder` ( `impl Into<String>` ) - Bedeutung in der Konstruktion der Szene und ein Hinweis in einem leeren Feld.
- `document` ( `RichDocument` ) - Formatierte Inhalte in nativen und Canvas-Rendern.

### kurze Bedeutung

Verwenden Sie die Bestellung, Suchnummer und einseitige Notes. Senden `key` und `action` so dass die Bearbeitung fokussiert und das erforderliche Modellfeld aktualisiert.

### Name und Ereignis

Fügen Sie `accessible_name` oder verwenden Field mit einer sichtbaren Unterschrift. Wenn Sie die Richtung erhalten, wird die Scene `ActionKind::Change` mit dem Text in `Action::value`. Enter kann ein einseitiges Feld senden.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.input)
