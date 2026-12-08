# Field

Gib einem Eingabefeld eine Beschriftung, Hilfe und Validierungsmeldung.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/field/) · [Eingebautes Beispiel](/playground/embed/components/field/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let note = use_state(String::new);
    let edit = on(ActionKind::Change, |e| note.set(e, e.action.value.clone()));
    view! { <Field key={edit} action={edit} label="Party number" value={note.get().as_str()}/> }
}
```

## Beispiel

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn field(cx: &mut Scope<'_>) -> Node {
    let code = use_state(|| String::from("42"));
    let edit = on(ActionKind::Change, |e| {
        code.set(e, e.action.value.clone())
    });
    let valid = code.get().parse::<u64>().is_ok_and(|n| n > 0);
    view! {
        <Field key={edit} action={edit} label="Project number" required value={code.get().as_str()}
               help={if valid { "The positive whole number" } else { "" }}
               error={if valid { "" } else { "Enter a number more than zero." }}/>
    }
}
```

## Methoden

- `new` ( `(u64, u64, impl Into<String>)` ) - Schlüssel, Änderungsaktion und Signatur.
- `value / placeholder` ( `impl Into<String>` ) - Bedeutung und Hinweis in einem leeren Feld.
- `kind` ( `InputKind` ) — Text, numerische oder Kalendereingabe an das DOM.
- `required / read_only / enabled` ( `bool` ) - Obligatorisch, zugängliche Bearbeitung und Aktivierung.
- `help / error` ( `impl Into<String>` ) — Eingabehinweis oder Verifizierungsergebnis.
- `multiline` ( `() → Field` ) - Wählen Sie einen Multi-Line-Editor aus.

### Unterschrift und Zustand

Verwenden Sie Field zum Signaturen, Hinweise und Fehler neben einem Feld. In DOM Signaturen und Beschreibungen sind mit dem Element verbunden und `required` wird an den Browser übertragen.

### Bedeutung und Überprüfung

Speichern Sie die Wert in einem Modell. Übermitteln `error` nach der Prüfung. Fehler ersetzt den Hinweis. `InputKind::Number` und `Date` wählen den Typ des einseitigen Felds in DOM und die native Anwendung prüft die Zeilenwert in der Szene.

[Rust API](/api/rust/ffcrate/struct.Field.html)
