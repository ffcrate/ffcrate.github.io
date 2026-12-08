# Form

Gruppiere Felder und sende ihre Werte mit einer Formularaktion.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/form/) · [Eingebautes Beispiel](/playground/embed/components/form/)

## JSX

```rust
use ffcrate::{ActionKind, Node, Semantic, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, field: Node) -> Node {
    let submitted = use_state(|| false);
    let submit = on_press(|e| submitted.set(e, true));
    // Browser submit and the press handler share the submit action ID.
    let submit_dom = cx.on("submit", ActionKind::Submit, |e| submitted.set(e, true));
    view! { <Form action={submit_dom} gap={10.0}>
        {field}
        <Button key={submit} action={submit} label="sending" semantic={Semantic::Submit}/>
        <Text text={if *submitted.get() { "Done" } else { "The Black" }}/>
    </Form> }
}
```

## Beispiel

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let sent = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let save = on_press(|e| sent.set(e, draft.get().clone()));
    view! {
        <Form gap={9.0}>
            <Field key={edit} action={edit} label="Comment" value={draft.get().as_str()}/>
            <Button key={save} action={save} label="sending" enabled={!draft.get().trim().is_empty()}/>
            <Text text={format!("Submitted: {}", sent.get())}/>
        </Form>
    }
}
```

## Methoden

- `Node::form` ( `() → Node` ) - Semantische Spalte mit HTML-Form.
- `action` ( `u64` ) — Webformular-Einreichungskennung.
- `Semantic::Submit` ( `Semantic` ) - Die Rolle des Buttons, der das HTML-Formular sendet.

### Versand

Stellen Sie `action` den Container und markieren Sie die Button `Semantic::Submit`. Im Web wird das Formular gesendet `ActionKind::Submit`. In Canvas und in der natürlichen Szenario verarbeiten Sie die `Press` Button und `Submit` einseitige Feld mit dem gleichen Speicher-Scenario.

### Daten und Fehler

Schreiben Sie die Reihen der Felder von `ActionKind::Change` in das Modell. Überprüfen Sie beim Versand das Modell, übertragen Sie den Fehler an einen bestimmten Field und speichern Sie den eingegebenen Text.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.form)
