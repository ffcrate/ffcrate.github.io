# VeeValidate → FFCrate

Bibliothek · Teilabdeckung

11.255 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/logaretm/vee-validate)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `useField, defineField, validateOnBlur` | Feld und Zustand von Dirty/Touched |
| `useForm, handleSubmit, useFieldArray` | Rust Formularmodell, stabile Schlüssel, Fehler |

## Funktion portieren

Feld und FieldArray mit stabilen Tasten, Pfadfehlern und Primärwerten abgleichen. Wählen Sie das schmutzige / berührte Modell aus und senden Sie den Handler.

### Wert des Feldes, Unschärfe und Validierung

Halten Sie den Text und den daraus resultierenden Typ getrennt, registrieren Sie für Unschärfe die Moment-Check-Regel.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Änderungen überprüfen**

Geben Sie den falschen Wert ein und überprüfen Sie die Reaktion vor und nach der Fokusänderung.

### Schema, Ergebnisse und Listen

Verknüpfen Sie Serverfehler mit der Feld-ID, einschließlich wiederkehrender Gruppen.

`form.rs`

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

**Änderungen überprüfen**

Entfernen Sie das Array-Element und stellen Sie sicher, dass Fehler mit dem korrekten Datensatz verbleiben.

[Referenz zum Beispiel](/de/components/form/)

## Ergebnis prüfen

Entfernen Sie das mittlere Element des Arrays und stellen Sie sicher, dass Name, Fehler und Fokus zum richtigen Feld gehören.

## Was FFCrate unterstützt

Prüfschaltungen und asynchrone Antworten werden vom Anwendungsmodell durchgeführt.

[FFCrate-Dokumentation](/de/components/form/) · [Primärquelle](https://vee-validate.logaretm.com/)
